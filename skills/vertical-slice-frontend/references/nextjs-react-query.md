# Next.js App Router + TanStack Query

For client-side data fetching against an external API. Next.js APIs change between major versions: check the docs for the installed version (`node_modules/next/dist/docs/` when present) before copying anything here.

## Layout

- Source in `src/`, alias `@/*` to `src/*`.
- Route groups for distinct shells, for example `app/(auth)` and `app/(site)`.
- `app/layout.tsx` stays a Server Component, so metadata and font optimization work. Client providers are composed in one place:

```tsx
// shared/providers/app-providers.tsx
"use client";

export function AppProviders({ children }: { children: ReactNode }) {
  return (
    <QueryProvider>
      <AuthProvider>{children}</AuthProvider>
    </QueryProvider>
  );
}
```

The query provider creates a new `QueryClient` per server render and reuses one in the browser, with a non-zero default `staleTime`.

## Query hook

```ts
// features/tasks/use-task.ts
"use client";

export const taskKeys = {
  all: ["tasks"] as const,
  detail: (id: number) => [...taskKeys.all, "detail", id] as const,
};

export function useTask(id: number) {
  return useQuery({
    queryKey: taskKeys.detail(id),
    queryFn: () => fetchTask(id),
    retry: (count, error) => !(error instanceof TaskNotFoundError) && count < 2,
  });
}
```

## Mutation hook

```ts
// features/tasks/use-create-task.ts
export function useCreateTask() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (request: CreateTaskRequest) => createTask(request),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: taskKeys.all }),
  });
}
```

To reuse one request's cache for a narrower view, call `useQuery` with the same key and a `select`.

## Thin page, feature-owned states

```tsx
// app/(site)/tasks/[id]/page.tsx
"use client";

export default function TaskPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = use(params);
  const taskId = Number(id);
  if (!Number.isSafeInteger(taskId) || taskId <= 0) notFound();

  return (
    <AppShell>
      <TaskDetail taskId={taskId} />
    </AppShell>
  );
}
```

```tsx
// features/tasks/components/task-detail.tsx
"use client";

export function TaskDetail({ taskId }: { taskId: number }) {
  const { data: task, isPending, error, refetch } = useTask(taskId);

  if (error instanceof TaskNotFoundError) notFound();
  if (isPending) return <TaskDetailSkeleton />;
  // Check for data, not isError: a failed background refetch keeps the cached data.
  if (!task) return <ErrorState message={error.message} onRetry={() => void refetch()} />;

  return <h1>{task.title}</h1>;
}
```

Inside the feature, `task-detail.tsx` imports the hook from `../use-task`, not from the feature's barrel.

## Barrels and `"use client"`

Put `"use client"` on the files that need it, not on `index.ts`.
