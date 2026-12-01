### React Component
```typescript
export function RequirementList({ initialFilter }: Props) {
  // 1. Router & Third-party Hooks
  const pathname = usePathname();
  const router = useRouter();

  // 2. Global State & Local State
  const { user } = useAuthStore();
  const [isOpen, setIsOpen] = useState(false);

  // 3. Data Fetching & Mutations (React Query, SWR, etc.)
  const { mutate: createRequirement } = useMutation({ ... });
  const { data: requirements, isLoading } = useRequirements({ filter: initialFilter });

  // 4. Derived State (useMemo, useCallback)
  const filteredItems = useMemo(
    () => requirements?.filter(r => r.status === 'active') ?? [],
    [requirements]
  );

  // 5. Side Effects (useEffect)
  useEffect(() => {
    // side effects only
  }, []);

  // 6. Event Handlers & Helper Functions
  const formatStatus = (status: string) => { ... };
  const handleSubmit = async (e: React.FormEvent) => { ... };

  // 7. Early Returns (Loading, Error states)
  if (isLoading) return <LoadingSpinner/>;

  // 8. Main Render
  return (
    <div>...</div>
  );
}
```
