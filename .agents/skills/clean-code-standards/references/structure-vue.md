### Vue Component (`<script setup>`)
```vue
<script setup lang="ts">
// 1. Props & Emits
const props = defineProps<{ initialFilter: string }>();
const emit = defineEmits<{ submit: [value: string] }>();

// 2. Router & Global State
const route = useRoute();
const authStore = useAuthStore();

// 3. Local State
const isOpen = ref(false);

// 4. Data Fetching (composables)
const { data: requirements, isLoading } = useRequirements({ filter: props.initialFilter });

// 5. Derived State (computed)
const filteredItems = computed(() => requirements.value?.filter(r => r.status === 'active') ?? []);

// 6. Side Effects (watch, onMounted)
onMounted(() => { /* side effects only */ });

// 7. Event Handlers & Helpers
function handleSubmit() { ... }
</script>

<template>
  <!-- 8. Early returns via v-if for loading/error, then main markup -->
</template>
```
