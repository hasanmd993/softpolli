<template>
  <div class="bg-navy-900 text-white rounded-xl p-6 sm:p-8 border border-slate-800">
    <h3 class="text-xl font-bold text-white mb-1">
      Send us a message
    </h3>
    <p class="text-xs text-slate-400 mb-6">
      Share a few details about what you're building and we'll get back to you.
    </p>

    <!-- Success State -->
    <div v-if="submitted" class="p-6 rounded-xl bg-navy-950 border border-slate-800 text-center">
      <div class="w-11 h-11 bg-emerald-500/15 text-emerald-400 rounded-full grid place-items-center mx-auto mb-3 text-lg">
        <i class="fa-solid fa-check"></i>
      </div>
      <h4 class="text-base font-bold text-white mb-1.5">Message received</h4>
      <p class="text-xs text-slate-400 max-w-md mx-auto leading-relaxed mb-5">
        Thanks for reaching out. Our team has received your inquiry and will reply via email or phone shortly.
      </p>
      <button
        @click="resetForm"
        class="inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-white/10 hover:bg-white/15 text-white text-xs font-semibold transition"
      >
        Send another message
      </button>
    </div>

    <!-- Form State -->
    <form v-else @submit.prevent="submit" class="space-y-4 text-xs">
      <!-- Hidden Honeypot for Anti-Spam Protection -->
      <input
        type="text"
        name="_honeypot"
        v-model="form._honeypot"
        class="hidden"
        tabindex="-1"
        autocomplete="off"
      />

      <!-- Name & Phone Grid -->
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div>
          <label class="block text-slate-300 text-[11px] font-semibold mb-1.5">
            Your Name <span class="text-brand">*</span>
          </label>
          <input
            v-model="form.name"
            type="text"
            placeholder="Tanvir Ahmed"
            required
            class="w-full bg-navy-950 border border-slate-700/80 rounded-lg px-3.5 py-2.5 text-white placeholder-slate-500 focus:outline-none focus:border-brand transition"
          />
          <div v-if="form.errors.name" class="text-red-400 text-[11px] mt-1">{{ form.errors.name }}</div>
        </div>

        <div>
          <label class="block text-slate-300 text-[11px] font-semibold mb-1.5">
            Phone / WhatsApp
          </label>
          <input
            v-model="form.phone"
            type="tel"
            placeholder="+880 1700-000000"
            class="w-full bg-navy-950 border border-slate-700/80 rounded-lg px-3.5 py-2.5 text-white placeholder-slate-500 focus:outline-none focus:border-brand transition"
          />
          <div v-if="form.errors.phone" class="text-red-400 text-[11px] mt-1">{{ form.errors.phone }}</div>
        </div>
      </div>

      <!-- Email & Service Grid -->
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div>
          <label class="block text-slate-300 text-[11px] font-semibold mb-1.5">
            Email Address <span class="text-brand">*</span>
          </label>
          <input
            v-model="form.email"
            type="email"
            placeholder="you@company.com"
            required
            class="w-full bg-navy-950 border border-slate-700/80 rounded-lg px-3.5 py-2.5 text-white placeholder-slate-500 focus:outline-none focus:border-brand transition"
          />
          <div v-if="form.errors.email" class="text-red-400 text-[11px] mt-1">{{ form.errors.email }}</div>
        </div>

        <div>
          <label class="block text-slate-300 text-[11px] font-semibold mb-1.5">
            Service / Topic <span class="text-brand">*</span>
          </label>
          <div class="relative">
            <select
              v-model="form.subject"
              class="w-full bg-navy-950 border border-slate-700/80 rounded-lg pl-3.5 pr-9 py-2.5 text-slate-200 focus:outline-none focus:border-brand transition appearance-none cursor-pointer"
            >
              <option value="Custom Software Development">Custom Software Development</option>
              <option value="Enterprise ERP & Inventory Solution">Enterprise ERP & Inventory Solution</option>
              <option value="POS & Retail Billing System">POS & Retail Billing System</option>
              <option value="Hospital & Diagnostic ERP">Hospital & Diagnostic ERP</option>
              <option value="Restaurant & Hospitality Software">Restaurant & Hospitality Software</option>
              <option value="High-Performance E-Commerce & Portal">High-Performance E-Commerce & Portal</option>
              <option value="Mobile App Development (iOS & Android)">Mobile App Development (iOS & Android)</option>
              <option value="Cyber Security & Cloud Infrastructure Audit">Cyber Security & Cloud Infrastructure Audit</option>
              <option value="General Architecture Consultation">General Architecture Consultation</option>
            </select>
            <i class="fa-solid fa-chevron-down absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 text-[10px] pointer-events-none"></i>
          </div>
        </div>
      </div>

      <!-- Message / Project Scope -->
      <div>
        <label class="block text-slate-300 text-[11px] font-semibold mb-1.5">
          Project Details <span class="text-brand">*</span>
        </label>
        <textarea
          v-model="form.message"
          rows="4"
          placeholder="Briefly describe your goals, timeline, or existing system..."
          required
          class="w-full bg-navy-950 border border-slate-700/80 rounded-lg p-3.5 text-white placeholder-slate-500 focus:outline-none focus:border-brand transition"
        ></textarea>
        <div v-if="form.errors.message" class="text-red-400 text-[11px] mt-1">{{ form.errors.message }}</div>
      </div>

      <button
        type="submit"
        :disabled="form.processing"
        class="w-full sm:w-auto px-7 py-3 bg-brand hover:bg-brand-light text-white font-bold rounded-lg text-xs transition disabled:opacity-50 inline-flex items-center justify-center gap-2 cursor-pointer"
      >
        <span v-if="form.processing" class="flex items-center gap-2">
          <i class="fa-solid fa-circle-notch fa-spin"></i> Sending...
        </span>
        <span v-else class="flex items-center gap-2">
          <span>Send Message</span>
          <i class="fa-solid fa-arrow-right text-[10px]"></i>
        </span>
      </button>
    </form>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useForm, usePage } from '@inertiajs/vue3';

const props = defineProps({
  initialSubject: {
    type: String,
    default: '',
  },
});

const page = usePage();
const submitted = ref(false);

const form = useForm({
  _token: page.props.csrf_token || '',
  _honeypot: '',
  name: '',
  phone: '',
  email: '',
  subject: props.initialSubject || 'Custom Software Development',
  message: '',
});

function cleanUrlParams() {
  if (typeof window !== 'undefined') {
    const url = new URL(window.location.href);
    const serviceParam = url.searchParams.get('service') || url.searchParams.get('solution');
    if (serviceParam) {
      form.subject = serviceParam;
    }
  }
}

onMounted(() => {
  cleanUrlParams();
});

function submit() {
  if (page.props.csrf_token) {
    form._token = page.props.csrf_token;
  }
  form.post('/contact', {
    preserveScroll: true,
    onSuccess: () => {
      submitted.value = true;
      form.reset('name', 'phone', 'email', 'message', '_honeypot');
    },
  });
}

function resetForm() {
  submitted.value = false;
  form.reset();
}
</script>
