### TypeScript / React
```typescript
// 1. React and Core Framework (Next.js)
import { Suspense, useMemo, useState } from 'react';
import Link from 'next/link';
import { usePathname, useRouter } from 'next/navigation';
import { useMutation, useQuery } from '@tanstack/react-query';

// 2. Third-party Libraries (Alphabetical by package name)
import { cn } from 'clsx';
import { ChevronDown, Search } from 'lucide-react';
import { useForm } from 'react-hook-form';
import { toast } from 'sonner';
import { z } from 'zod';
import { useStore } from 'zustand';

// 3. UI/Base Components (e.g., shadcn/ui)
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';

// 4. Global & Feature Components
import { RequirementStatusWidget } from '@/components/features/requirement-status';
import { Navbar } from '@/components/global/navbar';

// 5. Hooks, Services, Stores, and Utils
import { useRequirements } from '@/hooks';
import { requirementService } from '@/lib/services/requirement.service';
import { useAuthStore } from '@/lib/stores/auth.store';
import { cn as cnUtil } from '@/lib/utils';

// 6. Types and Interfaces (Always use `import type`)
import type { RequirementDto } from '@/lib/domain/requirement';
import type { PaginatedResponse } from '@/types/common';
```
