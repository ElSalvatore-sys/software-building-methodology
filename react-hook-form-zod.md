# React Hook Form + Zod Validation

## Overview

React Hook Form combined with Zod provides type-safe form validation with excellent TypeScript support, minimal re-renders, and schema-based validation.

## Installation

```bash
npm install react-hook-form zod @hookform/resolvers
```

## Basic Setup

### Schema Definition

```typescript
// schemas/auth.ts
import { z } from 'zod';

export const loginSchema = z.object({
  email: z
    .string()
    .min(1, 'Email is required')
    .email('Invalid email address'),
  password: z
    .string()
    .min(1, 'Password is required')
    .min(8, 'Password must be at least 8 characters'),
});

export type LoginFormData = z.infer<typeof loginSchema>;

export const signupSchema = z.object({
  name: z
    .string()
    .min(1, 'Name is required')
    .min(2, 'Name must be at least 2 characters'),
  email: z
    .string()
    .min(1, 'Email is required')
    .email('Invalid email address'),
  password: z
    .string()
    .min(1, 'Password is required')
    .min(8, 'Password must be at least 8 characters')
    .regex(
      /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/,
      'Password must contain uppercase, lowercase, and number'
    ),
  confirmPassword: z.string().min(1, 'Please confirm your password'),
}).refine((data) => data.password === data.confirmPassword, {
  message: 'Passwords do not match',
  path: ['confirmPassword'],
});

export type SignupFormData = z.infer<typeof signupSchema>;
```

### Form Component

```typescript
// components/LoginForm.tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { loginSchema, LoginFormData } from '@/schemas/auth';

export function LoginForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginFormData>({
    resolver: zodResolver(loginSchema),
    defaultValues: {
      email: '',
      password: '',
    },
  });

  const onSubmit = async (data: LoginFormData) => {
    try {
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        body: JSON.stringify(data),
      });

      if (!response.ok) throw new Error('Login failed');

      // Handle success
    } catch (error) {
      console.error(error);
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <label htmlFor="email">Email</label>
        <input
          {...register('email')}
          type="email"
          id="email"
          className={errors.email ? 'border-red-500' : ''}
        />
        {errors.email && (
          <p className="text-red-500 text-sm">{errors.email.message}</p>
        )}
      </div>

      <div>
        <label htmlFor="password">Password</label>
        <input
          {...register('password')}
          type="password"
          id="password"
          className={errors.password ? 'border-red-500' : ''}
        />
        {errors.password && (
          <p className="text-red-500 text-sm">{errors.password.message}</p>
        )}
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Signing in...' : 'Sign In'}
      </button>
    </form>
  );
}
```

## Advanced Patterns

### Nested Objects

```typescript
const addressSchema = z.object({
  street: z.string().min(1, 'Street is required'),
  city: z.string().min(1, 'City is required'),
  postalCode: z.string().regex(/^\d{5}$/, 'Invalid postal code'),
  country: z.string().min(1, 'Country is required'),
});

const profileSchema = z.object({
  name: z.string().min(1, 'Name is required'),
  email: z.string().email(),
  address: addressSchema,
  billingAddress: addressSchema.optional(),
});

// In form
<input {...register('address.street')} />
{errors.address?.street && <span>{errors.address.street.message}</span>}
```

### Array Fields (Dynamic Forms)

```typescript
// schemas/order.ts
const orderItemSchema = z.object({
  productId: z.string().min(1, 'Product is required'),
  quantity: z.number().min(1, 'Minimum quantity is 1'),
  price: z.number().positive('Price must be positive'),
});

const orderSchema = z.object({
  customerId: z.string().min(1, 'Customer is required'),
  items: z.array(orderItemSchema).min(1, 'At least one item required'),
  notes: z.string().optional(),
});

// components/OrderForm.tsx
import { useFieldArray, useForm } from 'react-hook-form';

function OrderForm() {
  const { register, control, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(orderSchema),
    defaultValues: {
      customerId: '',
      items: [{ productId: '', quantity: 1, price: 0 }],
      notes: '',
    },
  });

  const { fields, append, remove } = useFieldArray({
    control,
    name: 'items',
  });

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {fields.map((field, index) => (
        <div key={field.id} className="flex gap-4">
          <input
            {...register(`items.${index}.productId`)}
            placeholder="Product"
          />
          <input
            {...register(`items.${index}.quantity`, { valueAsNumber: true })}
            type="number"
            placeholder="Qty"
          />
          <input
            {...register(`items.${index}.price`, { valueAsNumber: true })}
            type="number"
            step="0.01"
            placeholder="Price"
          />
          <button type="button" onClick={() => remove(index)}>
            Remove
          </button>
        </div>
      ))}

      <button
        type="button"
        onClick={() => append({ productId: '', quantity: 1, price: 0 })}
      >
        Add Item
      </button>

      <button type="submit">Submit Order</button>
    </form>
  );
}
```

### Conditional Validation

```typescript
const paymentSchema = z.discriminatedUnion('method', [
  z.object({
    method: z.literal('credit_card'),
    cardNumber: z.string().regex(/^\d{16}$/, 'Invalid card number'),
    expiryDate: z.string().regex(/^\d{2}\/\d{2}$/, 'Invalid expiry (MM/YY)'),
    cvv: z.string().regex(/^\d{3,4}$/, 'Invalid CVV'),
  }),
  z.object({
    method: z.literal('paypal'),
    paypalEmail: z.string().email('Invalid PayPal email'),
  }),
  z.object({
    method: z.literal('bank_transfer'),
    iban: z.string().min(15, 'Invalid IBAN'),
    bic: z.string().min(8, 'Invalid BIC'),
  }),
]);

// Form with conditional fields
function PaymentForm() {
  const { register, watch } = useForm({
    resolver: zodResolver(paymentSchema),
  });

  const paymentMethod = watch('method');

  return (
    <form>
      <select {...register('method')}>
        <option value="credit_card">Credit Card</option>
        <option value="paypal">PayPal</option>
        <option value="bank_transfer">Bank Transfer</option>
      </select>

      {paymentMethod === 'credit_card' && (
        <>
          <input {...register('cardNumber')} placeholder="Card Number" />
          <input {...register('expiryDate')} placeholder="MM/YY" />
          <input {...register('cvv')} placeholder="CVV" />
        </>
      )}

      {paymentMethod === 'paypal' && (
        <input {...register('paypalEmail')} placeholder="PayPal Email" />
      )}

      {paymentMethod === 'bank_transfer' && (
        <>
          <input {...register('iban')} placeholder="IBAN" />
          <input {...register('bic')} placeholder="BIC" />
        </>
      )}
    </form>
  );
}
```

### Async Validation

```typescript
const usernameSchema = z.object({
  username: z
    .string()
    .min(3, 'Username must be at least 3 characters')
    .refine(
      async (username) => {
        const response = await fetch(`/api/check-username?q=${username}`);
        const { available } = await response.json();
        return available;
      },
      { message: 'Username is already taken' }
    ),
});

// For sync checking while typing
function UsernameForm() {
  const { register, setError, clearErrors } = useForm();

  const checkUsername = useDebouncedCallback(async (username: string) => {
    if (username.length < 3) return;

    const response = await fetch(`/api/check-username?q=${username}`);
    const { available } = await response.json();

    if (!available) {
      setError('username', { message: 'Username is already taken' });
    } else {
      clearErrors('username');
    }
  }, 500);

  return (
    <input
      {...register('username', {
        onChange: (e) => checkUsername(e.target.value),
      })}
    />
  );
}
```

## Reusable Form Components

### Form Field Wrapper

```typescript
// components/FormField.tsx
import { FieldError } from 'react-hook-form';

interface FormFieldProps {
  label: string;
  error?: FieldError;
  children: React.ReactNode;
  required?: boolean;
}

export function FormField({ label, error, children, required }: FormFieldProps) {
  return (
    <div className="space-y-1">
      <label className="block text-sm font-medium">
        {label}
        {required && <span className="text-red-500">*</span>}
      </label>
      {children}
      {error && (
        <p className="text-red-500 text-sm" role="alert">
          {error.message}
        </p>
      )}
    </div>
  );
}
```

### Input Component

```typescript
// components/Input.tsx
import { forwardRef } from 'react';
import { cn } from '@/lib/utils';

interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  error?: boolean;
}

export const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ error, className, ...props }, ref) => {
    return (
      <input
        ref={ref}
        className={cn(
          'w-full px-3 py-2 border rounded-md',
          'focus:outline-none focus:ring-2 focus:ring-blue-500',
          error && 'border-red-500 focus:ring-red-500',
          className
        )}
        {...props}
      />
    );
  }
);

Input.displayName = 'Input';
```

### Complete Form with Components

```typescript
function ProfileForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<ProfileFormData>({
    resolver: zodResolver(profileSchema),
  });

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <FormField label="Name" error={errors.name} required>
        <Input
          {...register('name')}
          error={!!errors.name}
          placeholder="Enter your name"
        />
      </FormField>

      <FormField label="Email" error={errors.email} required>
        <Input
          {...register('email')}
          type="email"
          error={!!errors.email}
          placeholder="Enter your email"
        />
      </FormField>

      <FormField label="Bio" error={errors.bio}>
        <textarea
          {...register('bio')}
          className="w-full px-3 py-2 border rounded-md"
          rows={4}
          placeholder="Tell us about yourself"
        />
      </FormField>

      <button
        type="submit"
        disabled={isSubmitting}
        className="w-full py-2 bg-blue-600 text-white rounded-md disabled:opacity-50"
      >
        {isSubmitting ? 'Saving...' : 'Save Profile'}
      </button>
    </form>
  );
}
```

## German-Specific Validation

```typescript
// schemas/german.ts
export const germanAddressSchema = z.object({
  straße: z.string().min(1, 'Straße ist erforderlich'),
  hausnummer: z.string().min(1, 'Hausnummer ist erforderlich'),
  plz: z
    .string()
    .regex(/^\d{5}$/, 'PLZ muss 5 Ziffern haben'),
  ort: z.string().min(1, 'Ort ist erforderlich'),
  land: z.literal('DE').default('DE'),
});

export const germanPhoneSchema = z
  .string()
  .regex(
    /^(\+49|0)[1-9]\d{1,14}$/,
    'Ungültige deutsche Telefonnummer'
  );

export const germanIBANSchema = z
  .string()
  .regex(
    /^DE\d{2}\s?\d{4}\s?\d{4}\s?\d{4}\s?\d{4}\s?\d{2}$/,
    'Ungültige deutsche IBAN'
  );
```

## Performance Tips

```typescript
// 1. Use mode: 'onBlur' for large forms
const form = useForm({
  resolver: zodResolver(schema),
  mode: 'onBlur', // Validate on blur instead of every change
});

// 2. Use shouldUnregister for conditional fields
<input {...register('conditionalField', { shouldUnregister: true })} />

// 3. Memoize expensive computations
const memoizedSchema = useMemo(() => createDynamicSchema(config), [config]);

// 4. Use FormProvider for deeply nested forms
<FormProvider {...methods}>
  <NestedComponent />
</FormProvider>
```

## Resources

- [React Hook Form Documentation](https://react-hook-form.com/)
- [Zod Documentation](https://zod.dev/)
- [@hookform/resolvers](https://github.com/react-hook-form/resolvers)
