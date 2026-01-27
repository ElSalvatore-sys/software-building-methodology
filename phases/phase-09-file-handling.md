# Phase 9: File Handling

**Storage, Uploads, and CDN**

---

## Overview

Implement file upload, storage, and delivery using Supabase Storage. Handle images, documents, and user-generated content.

---

## Prerequisites

- [ ] Phase 8 (Core Features) completed
- [ ] Supabase project configured
- [ ] RLS policies understood

---

## Methodology Reference

> From SAAS-DEVELOPMENT-METHODOLOGY-V2.md Part 18, Section 18.7

**Key Principles:**
- "Use managed storage (Supabase Storage) for simplicity"
- "Validate file types and sizes on both client and server"
- "Use signed URLs for private files, public URLs for public files"

---

## MCP Tools for This Phase

| Task | Primary MCP | Fallback MCP | Install Command |
|------|-------------|--------------|-----------------|
| Storage config | supabase | - | `npx @supabase/mcp-server` |

---

## Archon RAG Sources

| Topic | Search Query | Source ID |
|-------|-------------|-----------|
| Supabase Storage | "Supabase storage upload files" | 47d0203a7b9d285a |
| Image optimization | "Supabase image transformation" | 47d0203a7b9d285a |

---

## Step-by-Step Execution

### Step 1: Create Storage Buckets

In Supabase Dashboard → Storage:

1. Create **avatars** bucket (public):
   - Public: Yes
   - File size limit: 5MB
   - Allowed MIME types: image/jpeg, image/png, image/webp, image/gif

2. Create **documents** bucket (private):
   - Public: No
   - File size limit: 50MB
   - Allowed MIME types: application/pdf, image/*, text/*

3. Create **attachments** bucket (private):
   - Public: No
   - File size limit: 25MB

**SQL for bucket policies:**

```sql
-- Avatars: Users can upload their own avatar
CREATE POLICY "Users can upload own avatar"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (
  bucket_id = 'avatars' AND
  (storage.foldername(name))[1] = auth.uid()::text
);

CREATE POLICY "Avatars are publicly viewable"
ON storage.objects FOR SELECT
TO public
USING (bucket_id = 'avatars');

CREATE POLICY "Users can update own avatar"
ON storage.objects FOR UPDATE
TO authenticated
USING (
  bucket_id = 'avatars' AND
  (storage.foldername(name))[1] = auth.uid()::text
);

CREATE POLICY "Users can delete own avatar"
ON storage.objects FOR DELETE
TO authenticated
USING (
  bucket_id = 'avatars' AND
  (storage.foldername(name))[1] = auth.uid()::text
);

-- Documents: Workspace members can access
CREATE POLICY "Workspace members can upload documents"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (
  bucket_id = 'documents' AND
  EXISTS (
    SELECT 1 FROM public.workspace_members
    WHERE workspace_id = (storage.foldername(name))[1]::uuid
    AND user_id = auth.uid()
  )
);

CREATE POLICY "Workspace members can view documents"
ON storage.objects FOR SELECT
TO authenticated
USING (
  bucket_id = 'documents' AND
  EXISTS (
    SELECT 1 FROM public.workspace_members
    WHERE workspace_id = (storage.foldername(name))[1]::uuid
    AND user_id = auth.uid()
  )
);
```

**Verification:**
- [ ] Buckets created
- [ ] Policies configured
- [ ] File size limits set

---

### Step 2: Create Storage Service

Create `src/services/storage.ts`:

```typescript
import { supabase } from '@/lib/supabase'

export interface UploadOptions {
  bucket: 'avatars' | 'documents' | 'attachments'
  path: string
  file: File
  onProgress?: (progress: number) => void
}

export interface UploadResult {
  path: string
  publicUrl?: string
}

export class StorageService {
  private static readonly MAX_SIZES = {
    avatars: 5 * 1024 * 1024, // 5MB
    documents: 50 * 1024 * 1024, // 50MB
    attachments: 25 * 1024 * 1024, // 25MB
  }

  private static readonly ALLOWED_TYPES = {
    avatars: ['image/jpeg', 'image/png', 'image/webp', 'image/gif'],
    documents: ['application/pdf', 'image/jpeg', 'image/png', 'text/plain'],
    attachments: ['*'],
  }

  /**
   * Validate file before upload
   */
  static validateFile(bucket: keyof typeof this.MAX_SIZES, file: File): void {
    // Check size
    if (file.size > this.MAX_SIZES[bucket]) {
      const maxMB = this.MAX_SIZES[bucket] / 1024 / 1024
      throw new Error(`File too large. Maximum size is ${maxMB}MB`)
    }

    // Check type
    const allowedTypes = this.ALLOWED_TYPES[bucket]
    if (allowedTypes[0] !== '*' && !allowedTypes.includes(file.type)) {
      throw new Error(`Invalid file type. Allowed: ${allowedTypes.join(', ')}`)
    }
  }

  /**
   * Upload file to storage
   */
  static async upload({ bucket, path, file }: UploadOptions): Promise<UploadResult> {
    this.validateFile(bucket, file)

    const { data, error } = await supabase.storage
      .from(bucket)
      .upload(path, file, {
        cacheControl: '3600',
        upsert: true,
      })

    if (error) {
      throw new Error(`Upload failed: ${error.message}`)
    }

    // Get public URL for public buckets
    let publicUrl: string | undefined
    if (bucket === 'avatars') {
      const { data: urlData } = supabase.storage
        .from(bucket)
        .getPublicUrl(data.path)
      publicUrl = urlData.publicUrl
    }

    return { path: data.path, publicUrl }
  }

  /**
   * Upload user avatar
   */
  static async uploadAvatar(userId: string, file: File): Promise<string> {
    const extension = file.name.split('.').pop()
    const path = `${userId}/avatar.${extension}`

    const result = await this.upload({
      bucket: 'avatars',
      path,
      file,
    })

    return result.publicUrl!
  }

  /**
   * Upload workspace document
   */
  static async uploadDocument(
    workspaceId: string,
    file: File,
    folder?: string
  ): Promise<string> {
    const timestamp = Date.now()
    const safeName = file.name.replace(/[^a-zA-Z0-9.-]/g, '_')
    const path = folder
      ? `${workspaceId}/${folder}/${timestamp}-${safeName}`
      : `${workspaceId}/${timestamp}-${safeName}`

    const { path: storedPath } = await this.upload({
      bucket: 'documents',
      path,
      file,
    })

    return storedPath
  }

  /**
   * Get signed URL for private file
   */
  static async getSignedUrl(
    bucket: string,
    path: string,
    expiresIn = 3600
  ): Promise<string> {
    const { data, error } = await supabase.storage
      .from(bucket)
      .createSignedUrl(path, expiresIn)

    if (error) {
      throw new Error(`Failed to create signed URL: ${error.message}`)
    }

    return data.signedUrl
  }

  /**
   * Delete file
   */
  static async delete(bucket: string, path: string): Promise<void> {
    const { error } = await supabase.storage.from(bucket).remove([path])

    if (error) {
      throw new Error(`Failed to delete file: ${error.message}`)
    }
  }

  /**
   * List files in a folder
   */
  static async list(bucket: string, folder: string) {
    const { data, error } = await supabase.storage
      .from(bucket)
      .list(folder, {
        sortBy: { column: 'created_at', order: 'desc' },
      })

    if (error) {
      throw new Error(`Failed to list files: ${error.message}`)
    }

    return data
  }
}
```

**Verification:**
- [ ] Storage service created
- [ ] Validation working
- [ ] Upload/download working

---

### Step 3: Create Upload Components

Create `src/components/ui/file-upload.tsx`:

```typescript
import { useCallback, useState } from 'react'
import { useDropzone } from 'react-dropzone'
import { cn } from '@/lib/utils'
import { Button } from '@/components/ui/button'
import { Progress } from '@/components/ui/progress'
import { Upload, X, File, Image } from 'lucide-react'

interface FileUploadProps {
  accept?: Record<string, string[]>
  maxSize?: number
  onUpload: (file: File) => Promise<void>
  className?: string
  disabled?: boolean
}

export function FileUpload({
  accept,
  maxSize = 10 * 1024 * 1024,
  onUpload,
  className,
  disabled,
}: FileUploadProps) {
  const [uploading, setUploading] = useState(false)
  const [progress, setProgress] = useState(0)
  const [error, setError] = useState<string | null>(null)

  const onDrop = useCallback(
    async (acceptedFiles: File[]) => {
      const file = acceptedFiles[0]
      if (!file) return

      setError(null)
      setUploading(true)
      setProgress(0)

      try {
        // Simulate progress (Supabase doesn't provide upload progress)
        const progressInterval = setInterval(() => {
          setProgress((p) => Math.min(p + 10, 90))
        }, 100)

        await onUpload(file)

        clearInterval(progressInterval)
        setProgress(100)
      } catch (err) {
        setError(err instanceof Error ? err.message : 'Upload failed')
      } finally {
        setUploading(false)
        setTimeout(() => setProgress(0), 1000)
      }
    },
    [onUpload]
  )

  const { getRootProps, getInputProps, isDragActive } = useDropzone({
    onDrop,
    accept,
    maxSize,
    maxFiles: 1,
    disabled: disabled || uploading,
    onDropRejected: (rejections) => {
      const rejection = rejections[0]
      if (rejection?.errors[0]?.code === 'file-too-large') {
        setError(`File too large. Max size: ${maxSize / 1024 / 1024}MB`)
      } else {
        setError('Invalid file type')
      }
    },
  })

  return (
    <div className={className}>
      <div
        {...getRootProps()}
        className={cn(
          'border-2 border-dashed rounded-lg p-6 text-center cursor-pointer transition-colors',
          isDragActive && 'border-primary bg-primary/5',
          !isDragActive && 'border-muted-foreground/25 hover:border-muted-foreground/50',
          (disabled || uploading) && 'opacity-50 cursor-not-allowed'
        )}
      >
        <input {...getInputProps()} />
        <Upload className="mx-auto h-8 w-8 text-muted-foreground mb-2" />
        {isDragActive ? (
          <p>Drop the file here...</p>
        ) : (
          <p className="text-sm text-muted-foreground">
            Drag and drop a file here, or click to select
          </p>
        )}
      </div>

      {uploading && (
        <div className="mt-2">
          <Progress value={progress} className="h-2" />
          <p className="text-xs text-muted-foreground mt-1">
            Uploading... {progress}%
          </p>
        </div>
      )}

      {error && (
        <p className="text-sm text-destructive mt-2">{error}</p>
      )}
    </div>
  )
}
```

Install react-dropzone:

```bash
npm install react-dropzone
npx shadcn@latest add progress
```

Create `src/components/ui/avatar-upload.tsx`:

```typescript
import { useState } from 'react'
import { useAuth } from '@/context/AuthContext'
import { StorageService } from '@/services/storage'
import { useUpdateProfile } from '@/hooks/use-profile'
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar'
import { Button } from '@/components/ui/button'
import { showSuccess, showError } from '@/lib/toast'
import { Camera, Loader2 } from 'lucide-react'

interface AvatarUploadProps {
  currentUrl?: string
  onSuccess?: (url: string) => void
}

export function AvatarUpload({ currentUrl, onSuccess }: AvatarUploadProps) {
  const { user } = useAuth()
  const updateProfile = useUpdateProfile()
  const [uploading, setUploading] = useState(false)

  const handleFileChange = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0]
    if (!file || !user) return

    setUploading(true)

    try {
      const avatarUrl = await StorageService.uploadAvatar(user.id, file)
      await updateProfile.mutateAsync({ avatar_url: avatarUrl })
      showSuccess('Avatar updated')
      onSuccess?.(avatarUrl)
    } catch (error) {
      showError(error)
    } finally {
      setUploading(false)
    }
  }

  const getInitials = () => {
    return user?.email?.substring(0, 2).toUpperCase() || 'U'
  }

  return (
    <div className="relative inline-block">
      <Avatar className="h-24 w-24">
        <AvatarImage src={currentUrl} />
        <AvatarFallback className="text-lg">{getInitials()}</AvatarFallback>
      </Avatar>

      <label
        className={cn(
          'absolute bottom-0 right-0 p-2 rounded-full bg-primary text-primary-foreground cursor-pointer hover:bg-primary/90 transition-colors',
          uploading && 'opacity-50 cursor-not-allowed'
        )}
      >
        <input
          type="file"
          accept="image/jpeg,image/png,image/webp,image/gif"
          className="sr-only"
          onChange={handleFileChange}
          disabled={uploading}
        />
        {uploading ? (
          <Loader2 className="h-4 w-4 animate-spin" />
        ) : (
          <Camera className="h-4 w-4" />
        )}
      </label>
    </div>
  )
}
```

**Verification:**
- [ ] FileUpload component created
- [ ] AvatarUpload component created
- [ ] Upload UI working

---

### Step 4: Create File Display Components

Create `src/components/ui/file-list.tsx`:

```typescript
import { useState } from 'react'
import { StorageService } from '@/services/storage'
import { Button } from '@/components/ui/button'
import { showError } from '@/lib/toast'
import { File, Download, Trash2, ExternalLink } from 'lucide-react'
import { formatBytes, formatDate } from '@/lib/format'

interface FileItem {
  name: string
  id: string
  created_at: string
  metadata?: {
    size?: number
    mimetype?: string
  }
}

interface FileListProps {
  files: FileItem[]
  bucket: string
  folder: string
  onDelete?: (path: string) => void
}

export function FileList({ files, bucket, folder, onDelete }: FileListProps) {
  const [downloading, setDownloading] = useState<string | null>(null)

  const handleDownload = async (file: FileItem) => {
    setDownloading(file.id)

    try {
      const path = `${folder}/${file.name}`
      const signedUrl = await StorageService.getSignedUrl(bucket, path)
      window.open(signedUrl, '_blank')
    } catch (error) {
      showError(error)
    } finally {
      setDownloading(null)
    }
  }

  const handleDelete = async (file: FileItem) => {
    const path = `${folder}/${file.name}`
    try {
      await StorageService.delete(bucket, path)
      onDelete?.(path)
    } catch (error) {
      showError(error)
    }
  }

  if (!files.length) {
    return (
      <div className="text-center py-8 text-muted-foreground">
        No files yet
      </div>
    )
  }

  return (
    <div className="space-y-2">
      {files.map((file) => (
        <div
          key={file.id}
          className="flex items-center gap-3 p-3 rounded-lg border bg-card"
        >
          <File className="h-8 w-8 text-muted-foreground" />

          <div className="flex-1 min-w-0">
            <p className="font-medium truncate">{file.name}</p>
            <p className="text-xs text-muted-foreground">
              {file.metadata?.size && formatBytes(file.metadata.size)}
              {' • '}
              {formatDate(file.created_at)}
            </p>
          </div>

          <div className="flex items-center gap-1">
            <Button
              variant="ghost"
              size="icon"
              onClick={() => handleDownload(file)}
              disabled={downloading === file.id}
            >
              <Download className="h-4 w-4" />
            </Button>

            {onDelete && (
              <Button
                variant="ghost"
                size="icon"
                onClick={() => handleDelete(file)}
              >
                <Trash2 className="h-4 w-4" />
              </Button>
            )}
          </div>
        </div>
      ))}
    </div>
  )
}
```

Add format utilities `src/lib/format.ts`:

```typescript
export function formatBytes(bytes: number): string {
  if (bytes === 0) return '0 Bytes'

  const k = 1024
  const sizes = ['Bytes', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))

  return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i]
}

export function formatDate(date: string | Date): string {
  return new Intl.DateTimeFormat('en-US', {
    month: 'short',
    day: 'numeric',
    year: 'numeric',
  }).format(new Date(date))
}
```

**Verification:**
- [ ] FileList component created
- [ ] Download working
- [ ] Delete working

---

### Step 5: Create Image Optimization

Supabase supports image transformations:

```typescript
// src/lib/images.ts
import { supabase } from './supabase'

interface ImageTransformOptions {
  width?: number
  height?: number
  quality?: number
  format?: 'origin' | 'webp'
  resize?: 'cover' | 'contain' | 'fill'
}

export function getTransformedImageUrl(
  bucket: string,
  path: string,
  options: ImageTransformOptions = {}
): string {
  const { data } = supabase.storage
    .from(bucket)
    .getPublicUrl(path, {
      transform: {
        width: options.width,
        height: options.height,
        quality: options.quality || 80,
        format: options.format || 'webp',
        resize: options.resize || 'cover',
      },
    })

  return data.publicUrl
}

// Preset sizes
export const imageSizes = {
  thumbnail: { width: 100, height: 100 },
  small: { width: 300, height: 300 },
  medium: { width: 600, height: 600 },
  large: { width: 1200, height: 1200 },
}

export function getAvatarUrl(path: string, size: 'small' | 'medium' | 'large' = 'small') {
  const dimensions = imageSizes[size]
  return getTransformedImageUrl('avatars', path, dimensions)
}
```

**Verification:**
- [ ] Image transformations working
- [ ] WebP conversion working

---

## Quality Gates

### Must Pass Before Next Phase

- [ ] Storage buckets created
- [ ] RLS policies for storage configured
- [ ] Upload components working
- [ ] File validation (size, type) working
- [ ] Private files using signed URLs
- [ ] Public files using public URLs
- [ ] Delete functionality working

### Automated Checks

```bash
# Test file upload manually
# - Upload valid file (should succeed)
# - Upload oversized file (should fail)
# - Upload wrong type (should fail)
# - Download private file (should use signed URL)
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Upload fails silently | Missing bucket policy | Check storage RLS policies |
| Can't access file | Wrong URL type | Use signed URL for private buckets |
| Large file slow | No CDN | Enable Supabase CDN or use Cloudflare |
| Wrong MIME type | Client spoofing | Validate on server with Edge Function |

---

## Files Created/Modified

- `src/services/storage.ts` - Storage service
- `src/components/ui/file-upload.tsx` - Upload component
- `src/components/ui/avatar-upload.tsx` - Avatar upload
- `src/components/ui/file-list.tsx` - File list display
- `src/lib/images.ts` - Image utilities
- `src/lib/format.ts` - Format utilities

---

## Next Phase

→ [Phase 10: Search](./phase-10-search.md)

---

*Phase 9 enables file uploads and management in your SaaS.*
