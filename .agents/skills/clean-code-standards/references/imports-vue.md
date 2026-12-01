### TypeScript / Vue
```typescript
// 1. Vue Core & Framework (Nuxt/Router)
import { computed, onMounted, ref } from 'vue';
import { useRoute, useRouter } from 'vue-router';

// 2. Third-party Libraries (Alphabetical by package name)
import { useForm } from 'vee-validate';
import { z } from 'zod';

// 3. UI/Base Components
import BaseButton from '@/components/ui/BaseButton.vue';
import BaseInput from '@/components/ui/BaseInput.vue';

// 4. Global & Feature Components
import Navbar from '@/components/global/Navbar.vue';
import RequirementStatusWidget from '@/components/features/RequirementStatusWidget.vue';

// 5. Composables, Services, Stores, Utils
import { useRequirements } from '@/composables/useRequirements';
import { requirementService } from '@/lib/services/requirement.service';
import { useAuthStore } from '@/stores/auth.store';

// 6. Types (Always use `import type`)
import type { RequirementDto } from '@/lib/domain/requirement';
```
