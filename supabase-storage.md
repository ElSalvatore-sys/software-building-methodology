# Supabase Storage: File Uploads Guide

## Overview

Supabase Storage provides S3-compatible file storage with built-in CDN, image transformations, and Row Level Security integration.

## Setup

### Create Bucket

```sql
-- Via SQL (recommended for migrations)
INSERT INTO storage.buckets (id, name, public)
VALUES ('avatars', 'avatars', true);

INSERT INTO storage.buckets (id, name, public)
VALUES ('documents', 'documents', false);
```

### Storage Policies (RLS)

```sql
-- Allow authenticated users to upload to their own folder
CREATE POLICY "Users can upload own avatar"
ON storage.objects FOR INSERT
WITH CHECK (
  bucket_id = 'avatars' AND
  auth.role() = 'authenticated' AND
  (storage.foldername(name))[1] = auth.uid()::text
);

-- Allow public read access
CREATE POLICY "Public avatar access"
ON storage.objects FOR SELECT
USING (bucket_id = 'avatars');

-- Allow users to update/delete own files
CREATE POLICY "Users can manage own avatar"
ON storage.objects FOR UPDATE
USING (
  bucket_id = 'avatars' AND
  (storage.foldername(name))[1] = auth.uid()::text
);

CREATE POLICY "Users can delete own avatar"
ON storage.objects FOR DELETE
USING (
  bucket_id = 'avatars' AND
  (storage.foldername(name))[1] = auth.uid()::text
);

-- Private documents - owner only
CREATE POLICY "Users can manage own documents"
ON storage.objects FOR ALL
USING (
  bucket_id = 'documents' AND
  (storage.foldername(name))[1] = auth.uid()::text
);
```

## Standard Uploads (<6MB)

### React Component

```typescript
// components/ImageUploader.tsx
'use client';

import { useState } from 'react';
import { createClient } from '@/lib/supabase/client';
import { v4 as uuidv4 } from 'uuid';

interface ImageUploaderProps {
  bucket: string;
  onUpload: (url: string) => void;
  accept?: string;
  maxSize?: number; // in MB
}

export function ImageUploader({
  bucket,
  onUpload,
  accept = 'image/*',
  maxSize = 5,
}: ImageUploaderProps) {
  const [uploading, setUploading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const supabase = createClient();

  const handleUpload = async (event: React.ChangeEvent<HTMLInputElement>) => {
    const file = event.target.files?.[0];
    if (!file) return;

    // Validate file size
    if (file.size > maxSize * 1024 * 1024) {
      setError(`File must be less than ${maxSize}MB`);
      return;
    }

    setUploading(true);
    setError(null);

    try {
      // Get current user
      const { data: { user } } = await supabase.auth.getUser();
      if (!user) throw new Error('Not authenticated');

      // Generate unique filename
      const fileExt = file.name.split('.').pop();
      const fileName = `${uuidv4()}.${fileExt}`;
      const filePath = `${user.id}/${fileName}`;

      // Upload file
      const { error: uploadError } = await supabase.storage
        .from(bucket)
        .upload(filePath, file, {
          cacheControl: '3600',
          upsert: false,
        });

      if (uploadError) throw uploadError;

      // Get public URL
      const { data: { publicUrl } } = supabase.storage
        .from(bucket)
        .getPublicUrl(filePath);

      onUpload(publicUrl);
    } catch (err) {
      setError((err as Error).message);
    } finally {
      setUploading(false);
    }
  };

  return (
    <div>
      <input
        type="file"
        accept={accept}
        onChange={handleUpload}
        disabled={uploading}
      />
      {uploading && <p>Uploading...</p>}
      {error && <p className="text-red-500">{error}</p>}
    </div>
  );
}
```

### Drag and Drop

```typescript
// components/DropZone.tsx
import { useCallback, useState } from 'react';
import { useDropzone } from 'react-dropzone';

export function DropZone({ onUpload }: { onUpload: (files: File[]) => void }) {
  const [isDragging, setIsDragging] = useState(false);

  const onDrop = useCallback((acceptedFiles: File[]) => {
    setIsDragging(false);
    onUpload(acceptedFiles);
  }, [onUpload]);

  const { getRootProps, getInputProps } = useDropzone({
    onDrop,
    onDragEnter: () => setIsDragging(true),
    onDragLeave: () => setIsDragging(false),
    accept: {
      'image/*': ['.png', '.jpg', '.jpeg', '.gif', '.webp'],
    },
    maxSize: 5 * 1024 * 1024, // 5MB
    multiple: false,
  });

  return (
    <div
      {...getRootProps()}
      className={`
        border-2 border-dashed rounded-lg p-8 text-center cursor-pointer
        transition-colors
        ${isDragging ? 'border-blue-500 bg-blue-50' : 'border-gray-300'}
      `}
    >
      <input {...getInputProps()} />
      <p>Drag & drop an image here, or click to select</p>
      <p className="text-sm text-gray-500">Max size: 5MB</p>
    </div>
  );
}
```

## Resumable Uploads (TUS Protocol)

For files >6MB, use TUS resumable uploads:

```typescript
import { createClient } from '@/lib/supabase/client';

async function uploadLargeFile(file: File, bucket: string, path: string) {
  const supabase = createClient();

  const { data, error } = await supabase.storage
    .from(bucket)
    .uploadToSignedUrl(path, token, file, {
      // TUS options for resumable upload
    });

  return { data, error };
}
```

## Presigned URLs

### Generate Upload URL (Server-Side)

```typescript
// app/api/upload-url/route.ts
import { createClient } from '@/lib/supabase/server';

export async function POST(request: Request) {
  const { filename, contentType } = await request.json();

  const supabase = createClient();

  const { data: { user } } = await supabase.auth.getUser();
  if (!user) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }

  const filePath = `${user.id}/${filename}`;

  // Create signed upload URL
  const { data, error } = await supabase.storage
    .from('documents')
    .createSignedUploadUrl(filePath);

  if (error) {
    return Response.json({ error: error.message }, { status: 500 });
  }

  return Response.json({
    uploadUrl: data.signedUrl,
    path: filePath,
    token: data.token,
  });
}
```

### Client Upload to Presigned URL

```typescript
async function uploadWithPresignedUrl(file: File) {
  // Get presigned URL
  const { uploadUrl, path, token } = await fetch('/api/upload-url', {
    method: 'POST',
    body: JSON.stringify({
      filename: file.name,
      contentType: file.type,
    }),
  }).then((r) => r.json());

  // Upload directly to Supabase Storage
  const response = await fetch(uploadUrl, {
    method: 'PUT',
    headers: {
      'Content-Type': file.type,
    },
    body: file,
  });

  if (!response.ok) {
    throw new Error('Upload failed');
  }

  return path;
}
```

## Image Transformations

### On-the-Fly Transformations

```typescript
// Get transformed image URL
function getTransformedImageUrl(
  bucket: string,
  path: string,
  options: {
    width?: number;
    height?: number;
    quality?: number;
    format?: 'webp' | 'png' | 'jpg';
    resize?: 'cover' | 'contain' | 'fill';
  }
) {
  const supabase = createClient();

  const { data: { publicUrl } } = supabase.storage
    .from(bucket)
    .getPublicUrl(path, {
      transform: {
        width: options.width,
        height: options.height,
        quality: options.quality || 80,
        format: options.format,
        resize: options.resize || 'cover',
      },
    });

  return publicUrl;
}

// Usage
const thumbnailUrl = getTransformedImageUrl('avatars', 'user123/photo.jpg', {
  width: 150,
  height: 150,
  quality: 80,
  format: 'webp',
});
// Returns: .../avatars/user123/photo.jpg?width=150&height=150&quality=80&format=webp
```

### Responsive Images Component

```typescript
// components/ResponsiveImage.tsx
import Image from 'next/image';
import { createClient } from '@/lib/supabase/client';

interface ResponsiveImageProps {
  bucket: string;
  path: string;
  alt: string;
  sizes: string;
  className?: string;
}

export function ResponsiveImage({
  bucket,
  path,
  alt,
  sizes,
  className,
}: ResponsiveImageProps) {
  const supabase = createClient();

  const getUrl = (width: number) => {
    const { data: { publicUrl } } = supabase.storage
      .from(bucket)
      .getPublicUrl(path, {
        transform: { width, quality: 80, format: 'webp' },
      });
    return publicUrl;
  };

  return (
    <Image
      src={getUrl(800)}
      alt={alt}
      sizes={sizes}
      fill
      className={className}
      srcSet={`
        ${getUrl(400)} 400w,
        ${getUrl(800)} 800w,
        ${getUrl(1200)} 1200w
      `}
    />
  );
}
```

## CDN Caching

### Best Practices

```typescript
// Use unique filenames to avoid cache issues
const fileName = `${uuidv4()}-${file.name}`;

// Or use content hash
const hash = await crypto.subtle.digest('SHA-256', await file.arrayBuffer());
const hashHex = Array.from(new Uint8Array(hash))
  .map(b => b.toString(16).padStart(2, '0'))
  .join('');
const fileName = `${hashHex}.${fileExt}`;
```

### Cache Headers

```typescript
await supabase.storage
  .from('avatars')
  .upload(filePath, file, {
    cacheControl: '31536000', // 1 year for immutable files
    contentType: file.type,
  });
```

## Download Files

```typescript
// Public bucket
const { data: { publicUrl } } = supabase.storage
  .from('avatars')
  .getPublicUrl('user123/photo.jpg');

// Private bucket - signed URL
const { data, error } = await supabase.storage
  .from('documents')
  .createSignedUrl('user123/contract.pdf', 3600); // 1 hour expiry

// Download file content
const { data, error } = await supabase.storage
  .from('documents')
  .download('user123/contract.pdf');

if (data) {
  const blob = data;
  // Process blob
}
```

## Delete Files

```typescript
// Single file
await supabase.storage
  .from('avatars')
  .remove(['user123/old-photo.jpg']);

// Multiple files
await supabase.storage
  .from('documents')
  .remove([
    'user123/doc1.pdf',
    'user123/doc2.pdf',
  ]);

// List and delete folder
const { data: files } = await supabase.storage
  .from('avatars')
  .list('user123');

if (files?.length) {
  await supabase.storage
    .from('avatars')
    .remove(files.map(f => `user123/${f.name}`));
}
```

## Error Handling

```typescript
async function uploadWithErrorHandling(file: File) {
  const supabase = createClient();

  try {
    const { data, error } = await supabase.storage
      .from('avatars')
      .upload(filePath, file);

    if (error) {
      switch (error.message) {
        case 'Bucket not found':
          throw new Error('Storage not configured');
        case 'The resource already exists':
          throw new Error('File already exists');
        case 'Payload too large':
          throw new Error('File too large (max 50MB)');
        case 'Invalid JWT':
          throw new Error('Session expired, please login again');
        default:
          throw error;
      }
    }

    return data;
  } catch (error) {
    console.error('Upload failed:', error);
    throw error;
  }
}
```

## Resources

- [Supabase Storage Documentation](https://supabase.com/docs/guides/storage)
- [Image Transformations](https://supabase.com/docs/guides/storage/serving/image-transformations)
- [Storage RLS Policies](https://supabase.com/docs/guides/storage/security/access-control)
