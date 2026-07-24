<template>
  <div
    class="relative min-h-screen overflow-hidden bg-[radial-gradient(circle_at_top_left,_rgba(16,185,129,0.18),_transparent_32%),radial-gradient(circle_at_top_right,_rgba(6,182,212,0.18),_transparent_28%),linear-gradient(180deg,_#f8fffd_0%,_#eefbf8_52%,_#e9f3ff_100%)] px-4 py-8 sm:px-6 lg:px-8">
    <div
      class="pointer-events-none absolute inset-x-0 top-0 h-72 bg-[linear-gradient(180deg,rgba(255,255,255,0.7),transparent)]" />
    <div
      class="relative mx-auto grid min-h-[calc(100vh-4rem)] max-w-6xl items-center gap-6 lg:grid-cols-[1.05fr_0.95fr]">
      <section
        class="relative overflow-hidden rounded-[2rem] border border-white/70 bg-slate-950 p-8 text-white shadow-[0_30px_90px_rgba(15,23,42,0.28)] sm:p-10">
        <div
          class="absolute inset-0 bg-[radial-gradient(circle_at_top_right,_rgba(16,185,129,0.28),_transparent_26%),radial-gradient(circle_at_bottom_left,_rgba(56,189,248,0.22),_transparent_34%)]" />
        <div class="relative space-y-8">
          <div
            class="inline-flex items-center gap-2 rounded-full border border-white/10 bg-white/10 px-3 py-1 text-sm text-emerald-100 backdrop-blur">
            <span class="h-2 w-2 rounded-full bg-emerald-400" />
            Register with a clean Nuxt UI form
          </div>

          <div class="space-y-4">
            <h1 class="max-w-xl text-4xl font-semibold tracking-tight sm:text-5xl">
              Build your account with a form that feels polished and fast.
            </h1>
            <p class="max-w-xl text-base leading-7 text-slate-300 sm:text-lg">
              Validation happens as you type, the first error gets focus automatically,
              and the page stays visually calm even with a lot of fields.
            </p>
          </div>

          <div class="grid gap-3 sm:grid-cols-3">
            <div class="rounded-2xl border border-white/10 bg-white/5 p-4 backdrop-blur">
              <p class="text-sm text-slate-300">Validation</p>
              <p class="mt-1 text-2xl font-semibold">Live</p>
            </div>
            <div class="rounded-2xl border border-white/10 bg-white/5 p-4 backdrop-blur">
              <p class="text-sm text-slate-300">Focus</p>
              <p class="mt-1 text-2xl font-semibold">Accessible</p>
            </div>
            <div class="rounded-2xl border border-white/10 bg-white/5 p-4 backdrop-blur">
              <p class="text-sm text-slate-300">Style</p>
              <p class="mt-1 text-2xl font-semibold">Glossy</p>
            </div>
          </div>

          <div class="rounded-3xl border border-white/10 bg-white/5 p-5 backdrop-blur">
            <p class="text-sm font-medium uppercase tracking-[0.24em] text-emerald-200">
              What you get
            </p>
            <ul class="mt-4 grid gap-3 text-sm text-slate-200 sm:grid-cols-2">
              <li class="flex items-center gap-3 rounded-2xl bg-white/5 px-4 py-3">
                <UIcon name="i-lucide-check" class="text-emerald-300" /> Real-time error
                handling
              </li>
              <li class="flex items-center gap-3 rounded-2xl bg-white/5 px-4 py-3">
                <UIcon name="i-lucide-check" class="text-emerald-300" /> Smooth focus on
                submit
              </li>
              <li class="flex items-center gap-3 rounded-2xl bg-white/5 px-4 py-3">
                <UIcon name="i-lucide-check" class="text-emerald-300" /> Responsive
                two-column layout
              </li>
              <li class="flex items-center gap-3 rounded-2xl bg-white/5 px-4 py-3">
                <UIcon name="i-lucide-check" class="text-emerald-300" /> Clean success
                dataForm
              </li>
            </ul>
          </div>
        </div>
      </section>

      <section
        class="rounded-[2rem] border border-white/80 bg-white/85 p-4 shadow-[0_30px_90px_rgba(15,23,42,0.16)] backdrop-blur-xl sm:p-6">
        <UCard class="overflow-hidden border-0 bg-white/90 shadow-none ring-1 ring-slate-200/80">
          <template #header>
            <div class="space-y-2">
              <p class="text-sm font-medium uppercase tracking-[0.24em] text-emerald-700">
                Create account
              </p>
              <h2 class="text-2xl font-semibold tracking-tight text-slate-950">
                Sign up in a few clean steps
              </h2>
              <p class="text-sm leading-6 text-slate-600">
                The form validates on input, change, and blur so mistakes surface early.
              </p>
            </div>
          </template>

          <UForm ref="form" :state="dataForm" :schema="validationRules" class="space-y-5" @submit="onSubmit">
            <div class="grid gap-5 sm:grid-cols-2">
              <UFormField label="Full name" name="fullName">
                <UInput v-model="dataForm.fullName" icon="i-lucide-user-round" placeholder="Aira Putri"
                  class="w-full" />
              </UFormField>

              <UFormField label="Work email" name="email">
                <UInput v-model="dataForm.email" icon="i-lucide-mail" placeholder="aira@company.com" type="email"
                  class="w-full" />
              </UFormField>

              <UFormField label="Username" name="username">
                <UInput v-model="dataForm.username" icon="i-lucide-at-sign" placeholder="airaputri" class="w-full" />
              </UFormField>

              <UFormField label="Company" name="company" class="sm:col-span-2">
                <UInput v-model="dataForm.company" icon="i-lucide-building-2" placeholder="Northwind Studio"
                  class="w-full" />
              </UFormField>

              <UFormField label="Job title" name="jobTitle">
                <UInput v-model="dataForm.jobTitle" icon="i-lucide-badge-info" placeholder="Product Designer"
                  class="w-full" />
              </UFormField>

              <UFormField label="Phone number" name="phoneNumber">
                <UInput v-model="dataForm.phoneNumber" icon="i-lucide-phone" placeholder="08xx xxxx xxxx"
                  class="w-full" />
              </UFormField>

              <UFormField label="Website" name="website">
                <UInput v-model="dataForm.website" icon="i-lucide-globe" placeholder="https://example.com"
                  class="w-full" />
              </UFormField>

              <UFormField label="Country" name="country">
                <UInput v-model="dataForm.country" icon="i-lucide-map-pinned" placeholder="Thailand" class="w-full" />
              </UFormField>

              <UFormField label="City" name="city">
                <UInput v-model="dataForm.city" icon="i-lucide-buildings" placeholder="Bangkok" class="w-full" />
              </UFormField>

              <UFormField label="Address" name="address" class="sm:col-span-2">
                <UInput v-model="dataForm.address" icon="i-lucide-map" placeholder="123 Sukhumvit Road"
                  class="w-full" />
              </UFormField>

              <UFormField label="Timezone" name="timezone">
                <UInput v-model="dataForm.timezone" icon="i-lucide-clock-3" placeholder="Asia/Bangkok" class="w-full" />
              </UFormField>

              <UFormField label="Referral code" name="referralCode">
                <UInput v-model="dataForm.referralCode" icon="i-lucide-ticket" placeholder="FRIEND-2026"
                  class="w-full" />
              </UFormField>

              <UFormField label="Password" name="password">
                <UInput v-model="dataForm.password" icon="i-lucide-lock-keyhole" placeholder="At least 8 characters"
                  type="password" class="w-full" />
              </UFormField>

              <UFormField label="Confirm password" name="confirmPassword">
                <UInput v-model="dataForm.confirmPassword" icon="i-lucide-lock-keyhole" placeholder="Repeat password"
                  type="password" class="w-full" />
              </UFormField>

              <UFormField label="Notes" name="notes" class="sm:col-span-2">
                <UTextarea v-model="dataForm.notes" placeholder="Add anything useful for the onboarding team..."
                  :rows="4" class="w-full" />
              </UFormField>
            </div>

            <UFormField name="acceptTerms">
              <UCheckbox v-model="dataForm.acceptTerms" name="acceptTerms"
                label="I agree to the Terms of Service and Privacy Policy" />
            </UFormField>

            <UAlert v-if="submitted" color="success" variant="soft" icon="i-lucide-circle-check-big"
              title="Account ready"
              description="Your registration has been captured and the form is ready for the next step." />

            <div class="flex flex-col gap-3 sm:flex-row">
              <UButton type="submit" size="lg" class="justify-center sm:flex-1">
                Create account
              </UButton>
              <UButton type="button" color="neutral" variant="soft" size="lg" class="justify-center sm:flex-none"
                @click="resetForm">
                Reset
              </UButton>
            </div>
          </UForm>
        </UCard>
      </section>
    </div>
  </div>
</template>

<script setup lang="ts">
import * as z from "zod";
import type { FormSubmitEvent } from "@nuxt/ui";

const todoDataUrl = "https://jsonplaceholder.typicode.com/todos?_limit=10";

onMounted(async () => {
  console.log("mounted");
  console.log("mounted todsob data", dataForm);
  const response = await $fetch<any>(todoDataUrl);
  const parsed = z.array(z.object()).safeParse(response);
  console.log("parsed todsob data", parsed);
  if (parsed.success) {
    dataForm.todsob = parsed.data;
  }

  console.log("todsob data", dataForm);
  console.log("mounteddd");
});

const validationRules = z
  .object({
    fullName: z.string().min(2, "Please enter your full name"),
    email: z.email("Please enter a valid email address"),
    username: z.string().min(3, "Please enter a username"),
    company: z.string().min(2, "Please enter your company name"),
    jobTitle: z.string().min(2, "Please enter your job title"),
    phoneNumber: z.string().min(8, "Please enter your phone number"),
    website: z.string().url("Please enter a valid website URL"),
    country: z.string().min(2, "Please enter your country"),
    city: z.string().min(2, "Please enter your city"),
    address: z.string().min(5, "Please enter your address"),
    timezone: z.string().min(3, "Please enter your timezone"),
    referralCode: z.string().min(3, "Please enter a referral code"),
    password: z.string().min(8, "Password must be at least 8 characters"),
    confirmPassword: z.string().min(8, "Please confirm your password"),
    notes: z.string(),
    acceptTerms: z.boolean().refine((value) => value === true, {
      message: "You must accept the terms to continue"
    }),
    todsob: z.array(z.any())
  })
  .refine((data) => data.password === data.confirmPassword, {
    message: "Passwords do not match",
    path: ["confirmPassword"]
  });

type Schema = z.output<typeof validationRules>;

// const dataForm = reactive<Partial<Schema>>({
//   fullName: "",
//   email: "",
//   company: "",
//   password: "",
//   confirmPassword: "",
//   acceptTerms: false,
// });
// สรุปสั้นๆ: ถ้าใช้ Partial<Schema> จะ “ยืดหยุ่นกว่า” เพราะฟิลด์ในฟอร์มอาจยังว่างหรือยังไม่ถูกกรอกครบ ส่วน reactive({...}) จะตรงและเข้มกว่า เพราะ TypeScript มองว่าคุณมีโครงสร้างตาม object ที่ประกาศไว้แล้ว
const dataForm = reactive({
  firstName: "",
  lastName: "",
  fullName: "",
  email: "",
  username: "",
  company: "",
  jobTitle: "",
  phoneNumber: "",
  website: "",
  country: "",
  city: "",
  address: "",
  timezone: "",
  referralCode: "",
  password: "",
  confirmPassword: "",
  notes: "",
  acceptTerms: false,
  todsob: [] as any[],
});

const form = useTemplateRef("form");
const submitted = ref(false);

function onSubmit(event: FormSubmitEvent<Schema>) {
  submitted.value = true;
  console.log("Registration form submitted", event.data);
}

function resetForm() {
  submitted.value = false;
  form.value?.clear();
  dataForm.firstName = "";
  dataForm.lastName = "";
  dataForm.fullName = "";
  dataForm.email = "";
  dataForm.username = "";
  dataForm.company = "";
  dataForm.jobTitle = "";
  dataForm.phoneNumber = "";
  dataForm.website = "";
  dataForm.country = "";
  dataForm.city = "";
  dataForm.address = "";
  dataForm.timezone = "";
  dataForm.referralCode = "";
  dataForm.password = "";
  dataForm.confirmPassword = "";
  dataForm.notes = "";
  dataForm.acceptTerms = false;
  dataForm.todsob = [];
}
</script>
