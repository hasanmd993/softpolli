<template>
  <MainLayout>
    <MetaHead
      title="Smart Software Solutions For Modern Businesses"
      description="SoftPolli delivers world-class software engineering, cloud architecture, and digital transformation systems for modern enterprises."
      image="/images/SP-logo.png"
    />

    <!-- ============ HERO SLIDER ============ -->
    <HeroSlider />

    <!-- ============ OUR PRODUCTS ============ -->
    <section id="products" class="py-20 bg-white border-b border-slate-100">
      <div class="max-w-[92%] xl:max-w-[85%] mx-auto px-6">
        <!-- Section Header -->
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
          <div class="max-w-2xl">
            <p class="text-brand font-bold tracking-[0.2em] text-xs uppercase mb-3">
              OUR PRODUCTS
            </p>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-950 tracking-tight leading-tight">
              Ready-to-Deploy Software for Daily Operations
            </h2>
            <p class="mt-3 text-slate-600 text-sm leading-relaxed">
              Modular ERP, CRM, and POS platforms built for multi-branch inventory, offline billing, and role-based workflows.
            </p>
          </div>
          <Link
            href="/#contact"
            class="inline-flex items-center gap-2 border border-slate-200 hover:border-brand hover:text-brand text-xs font-bold px-5 py-2.5 rounded-lg transition shrink-0"
          >
            <span>Request a Demo</span>
            <i class="fa-solid fa-arrow-right text-[10px]"></i>
          </Link>
        </div>

        <!-- Products Continuous Infinite Carousel (pauses on hover) -->
        <div class="products-marquee overflow-hidden">
          <div class="products-marquee-track flex gap-5 w-max">
            <div
              v-for="(product, idx) in marqueeProducts"
              :key="`${product.id}-${idx}`"
              class="shrink-0 w-[280px] sm:w-[300px] lg:w-[310px] bg-slate-50/70 rounded-xl border border-slate-200 p-6 flex flex-col justify-between hover:border-slate-300 transition-colors"
            >
              <div>
                <div class="w-10 h-10 rounded-lg bg-white border border-slate-200 text-brand flex items-center justify-center text-base mb-4">
                  <i :class="['fa-solid', product.icon]"></i>
                </div>
                <h3 class="font-bold text-base text-navy-950 mb-2">{{ product.title }}</h3>
                <p class="text-xs text-slate-600 leading-relaxed line-clamp-3">{{ product.description }}</p>
              </div>
              <div class="mt-5 pt-4 border-t border-slate-200/80">
                <Link
                  :href="`/contact?service=${encodeURIComponent(product.title)}`"
                  class="inline-flex items-center gap-1.5 text-xs font-bold text-brand hover:underline"
                >
                  <span>Inquire</span>
                  <i class="fa-solid fa-arrow-right text-[10px]"></i>
                </Link>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ============ SERVICES SHOWCASE ============ -->
    <section id="services" class="bg-navy-900 text-white py-20 border-b border-slate-800">
      <div class="max-w-[92%] xl:max-w-[85%] mx-auto px-6">
        <div class="flex flex-col md:flex-row md:items-end md:justify-between gap-6 mb-12">
          <div class="max-w-2xl">
            <p class="text-brand font-bold tracking-[0.2em] text-xs uppercase mb-3">
              SERVICES
            </p>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight leading-tight">
              Engineering, Cloud &amp; Growth Services
            </h2>
            <p class="mt-3 text-slate-400 text-xs sm:text-sm leading-relaxed">
              From custom web and mobile applications to server hardening and SEO, we handle build, deployment, and maintenance.
            </p>
          </div>
          <Link
            href="/services"
            class="inline-flex items-center gap-2 border border-white/20 hover:border-brand hover:text-brand text-xs font-bold px-5 py-2.5 rounded-lg transition shrink-0"
          >
            <span>Explore All Services</span>
            <i class="fa-solid fa-arrow-right text-[10px]"></i>
          </Link>
        </div>

        <!-- Compact Services Grid (Top 6) -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
          <article
            v-for="service in services.slice(0, 6)"
            :key="service.id"
            class="rounded-xl bg-navy-950 border border-slate-800 p-6 flex flex-col justify-between hover:border-slate-700 transition-colors"
          >
            <div>
              <span class="text-[11px] font-bold uppercase tracking-wider text-brand block mb-2">
                {{ service.tag }}
              </span>
              <h3 class="font-bold text-lg text-white mb-2.5 leading-snug">
                {{ service.title }}
              </h3>
              <div
                class="text-xs text-slate-300 leading-relaxed prose prose-invert prose-xs max-w-none line-clamp-3"
                v-html="sanitizeHtml(service.description)"
              ></div>
            </div>
            <div class="mt-6 pt-4 border-t border-slate-800/80 flex items-center justify-between">
              <Link
                :href="`/services#${service.slug}`"
                class="text-xs font-semibold text-slate-400 hover:text-white transition"
              >
                View Details
              </Link>
              <Link
                :href="`/contact?service=${encodeURIComponent(service.title)}`"
                class="inline-flex items-center gap-1.5 text-xs font-bold text-brand hover:underline"
              >
                <span>Inquire</span>
                <i class="fa-solid fa-arrow-right text-[10px]"></i>
              </Link>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- ============ FEATURED PROJECTS / PORTFOLIO ============ -->
    <section id="projects" class="py-24 bg-white">
      <div class="max-w-[92%] xl:max-w-[85%] mx-auto px-6">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-16">
          <div>
            <p class="text-brand font-bold tracking-[0.2em] text-xs uppercase mb-3">
              PORTFOLIO SHOWCASE
            </p>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-900 leading-tight">
              Selected Digital Products & Platforms
            </h2>
          </div>
          <Link
            href="/portfolio"
            class="inline-flex items-center gap-2 border border-slate-200 hover:border-brand hover:text-brand text-xs font-bold px-5 py-2.5 rounded-lg transition"
          >
            Explore All Projects <i class="fa-solid fa-arrow-right text-[10px]"></i>
          </Link>
        </div>

        <div class="space-y-16">
          <article
            v-for="(project, index) in projects"
            :key="project.id"
            class="grid md:grid-cols-2 gap-10 items-center border-b border-slate-100 pb-16"
          >
            <div :class="index % 2 === 1 ? 'md:order-2' : ''">
              <span class="stroke-number text-5xl sm:text-6xl font-extrabold block mb-2">{{ project.number }}</span>
              <p class="text-brand text-xs font-bold tracking-wider mb-2 uppercase">{{ project.title }} — {{ project.category }}</p>
              <h3 class="text-2xl sm:text-3xl font-extrabold text-navy-900 leading-snug mb-3">
                {{ project.tagline }}
              </h3>
              <div class="text-slate-500 text-xs sm:text-sm leading-relaxed mb-6 prose prose-xs sm:prose-sm max-w-none prose-slate [&_p]:mb-2 [&_ul]:list-disc [&_ul]:ml-4" v-html="sanitizeHtml(project.description)"></div>
              <div class="flex items-center gap-4">
                <a
                  :href="project.live_url"
                  target="_blank"
                  class="inline-flex items-center gap-2 bg-brand hover:bg-brand-light text-white text-xs font-bold px-5 py-2.5 rounded-lg transition"
                >
                  Live Preview <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                </a>
                <span class="text-xs text-slate-400 font-medium">
                  <i class="fa-solid fa-bolt text-brand mr-1"></i> {{ project.metrics }}
                </span>
              </div>
            </div>

            <div :class="index % 2 === 1 ? 'md:order-1' : ''" class="rounded-xl overflow-hidden border border-slate-200 h-[280px] sm:h-[340px]">
              <img
                :src="project.image"
                :alt="project.title"
                class="w-full h-full object-cover"
              />
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- ============ ABOUT US ============ -->
    <section id="about" class="py-20 bg-slate-50 border-y border-slate-200/80">
      <div class="max-w-[92%] xl:max-w-[85%] mx-auto px-6">
        <div class="grid lg:grid-cols-12 gap-12 lg:gap-16 items-center">
          <!-- Left: Team Photo (5 cols on lg, 6 cols on xl) -->
          <div class="lg:col-span-5 xl:col-span-6">
            <div class="rounded-xl overflow-hidden border border-slate-200 h-[360px] sm:h-[420px]">
              <img
                src="/images/happymeeting.jpg"
                alt="SoftPolli Engineering Team Collaboration"
                class="w-full h-full object-cover"
              />
            </div>
          </div>

          <!-- Right: Story, Impact Metrics & Tech Stack (7 cols on lg, 6 cols on xl) -->
          <div class="lg:col-span-7 xl:col-span-6">
            <p class="text-brand font-bold tracking-[0.2em] text-xs uppercase mb-3">
              ABOUT SOFTPOLLI
            </p>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-900 leading-tight mb-5">
              Your Dedicated Software Engineering & Architecture Partner
            </h2>
            <p class="text-slate-600 text-sm leading-relaxed mb-4">
              Founded in Dhaka in 2025, SoftPolli was created with a clear purpose: to engineer dependable, high-performance software systems that eliminate operational bottlenecks and drive sustained business growth.
            </p>
            <p class="text-slate-500 text-xs sm:text-sm leading-relaxed mb-8">
              We partner directly with founders and enterprise leaders to architect custom multi-branch ERPs, high-conversion web platforms, and automated workflow engines tailored specifically to their operational scale.
            </p>

            <!-- 4 Modern Metric Cards Grid -->
            <div class="grid grid-cols-2 gap-4 mb-8">
              <div class="p-4 sm:p-5 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand/30 transition group">
                <span class="text-2xl sm:text-3xl font-extrabold text-brand block mb-1">15+</span>
                <p class="text-xs font-bold text-navy-900">Systems Delivered</p>
                <p class="text-[11px] text-slate-500 mt-0.5">Custom ERPs, Web &amp; POS</p>
              </div>

              <div class="p-4 sm:p-5 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand/30 transition group">
                <span class="text-2xl sm:text-3xl font-extrabold text-navy-900 block mb-1">100%</span>
                <p class="text-xs font-bold text-navy-900">Code Ownership</p>
                <p class="text-[11px] text-slate-500 mt-0.5">Full repository handover</p>
              </div>

              <div class="p-4 sm:p-5 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand/30 transition group">
                <span class="text-2xl sm:text-3xl font-extrabold text-navy-900 block mb-1">2025</span>
                <p class="text-xs font-bold text-navy-900">Founded in Dhaka</p>
                <p class="text-[11px] text-slate-500 mt-0.5">Shyamoli engineering office</p>
              </div>

              <div class="p-4 sm:p-5 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-brand/30 transition group">
                <span class="text-2xl sm:text-3xl font-extrabold text-emerald-600 block mb-1">2 Weeks</span>
                <p class="text-xs font-bold text-navy-900">Sprint Cadence</p>
                <p class="text-[11px] text-slate-500 mt-0.5">Weekly staging demos</p>
              </div>
            </div>

            <!-- CTA Actions -->
            <div class="flex flex-wrap items-center gap-4">
              <Link
                href="/about"
                class="inline-flex items-center gap-2 bg-navy-900 hover:bg-navy-800 text-white text-xs font-bold px-6 py-3 rounded-lg transition"
              >
                Our Story & Leadership <i class="fa-solid fa-arrow-right text-xs"></i>
              </Link>
              <Link
                href="/services"
                class="inline-flex items-center gap-2 border border-slate-200 hover:border-brand hover:text-brand text-xs font-semibold px-6 py-3 rounded-lg transition"
              >
                Explore Services
              </Link>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ============ TEAM MEMBERS SLIDER ============ -->
    <section class="bg-navy-900 text-white py-24">
      <div class="max-w-[92%] xl:max-w-[85%] mx-auto px-6">
        <TeamSlider :team-members="teamMembers" />
      </div>
    </section>

    <!-- ============ CLIENT TESTIMONIALS ============ -->
    <section class="py-20 bg-slate-50 border-b border-slate-200/80">
      <div class="max-w-[92%] xl:max-w-[85%] mx-auto px-6">
        <div class="max-w-2xl mb-10">
          <p class="text-brand font-bold tracking-[0.2em] text-xs uppercase mb-2.5">
            CLIENT TESTIMONIALS
          </p>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-navy-950 tracking-tight leading-tight">
            What our clients say
          </h2>
        </div>

        <TestimonialDeck :testimonials="testimonials" />
      </div>
    </section>

    <!-- ============ CONTACT US ============ -->
    <section id="contact" class="bg-navy-950 text-white py-20 border-t border-slate-800">
      <div class="max-w-[92%] xl:max-w-[85%] mx-auto px-6">
        <div class="grid lg:grid-cols-12 gap-12 items-start">
          <!-- Left: Direct Contact Details (5 cols) -->
          <div class="lg:col-span-5 space-y-8">
            <div>
              <p class="text-brand font-bold tracking-[0.2em] text-xs uppercase mb-3">
                CONTACT US
              </p>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight leading-tight mb-4">
                Let's talk about your project.
              </h2>
              <p class="text-slate-400 text-sm leading-relaxed">
                Reach out for custom ERP, POS, web, or mobile development—or visit our Shyamoli office in Dhaka.
              </p>
            </div>

            <dl class="space-y-5 text-sm border-t border-slate-800 pt-6">
              <div class="flex items-start gap-3.5">
                <i class="fa-solid fa-location-dot text-brand mt-1 w-4 text-center shrink-0"></i>
                <div>
                  <dt class="text-xs font-semibold uppercase tracking-wider text-slate-400">Office</dt>
                  <dd class="text-slate-200 mt-0.5 leading-relaxed">
                    {{ settings.contact_address || '2B/4 Ring Road, Shyamoli, Dhaka 1207, Bangladesh' }}
                  </dd>
                  <a
                    :href="settings.google_maps_url || 'https://maps.google.com'"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-1 text-xs font-semibold text-brand hover:underline mt-1"
                  >
                    Open in Google Maps <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                  </a>
                </div>
              </div>

              <div class="flex items-start gap-3.5">
                <i class="fa-solid fa-phone text-brand mt-1 w-4 text-center shrink-0"></i>
                <div>
                  <dt class="text-xs font-semibold uppercase tracking-wider text-slate-400">Phone &amp; WhatsApp</dt>
                  <dd class="mt-0.5 flex flex-wrap items-center gap-x-4 gap-y-1">
                    <a
                      :href="`tel:${cleanPhone(settings.contact_phone || '+880 1700-000000')}`"
                      class="text-white hover:text-brand font-medium transition"
                    >
                      {{ settings.contact_phone || '+880 1700-000000' }}
                    </a>
                    <a
                      :href="`https://wa.me/${cleanPhone(settings.whatsapp_phone_number || settings.contact_phone || '8801700000000')}?text=Hello%20SoftPolli%2C%20I%20would%20like%20to%20discuss%20a%20software%20project.`"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="text-emerald-400 hover:underline text-xs font-semibold inline-flex items-center gap-1"
                    >
                      <i class="fa-brands fa-whatsapp"></i> WhatsApp
                    </a>
                  </dd>
                </div>
              </div>

              <div class="flex items-start gap-3.5">
                <i class="fa-regular fa-envelope text-brand mt-1 w-4 text-center shrink-0"></i>
                <div>
                  <dt class="text-xs font-semibold uppercase tracking-wider text-slate-400">Email</dt>
                  <dd class="mt-0.5 flex flex-wrap items-center gap-x-4 gap-y-1">
                    <a :href="`mailto:${settings.contact_email || 'info@softpolli.com'}`" class="text-white hover:text-brand font-medium transition">
                      {{ settings.contact_email || 'info@softpolli.com' }}
                    </a>
                    <a :href="`mailto:${settings.support_email || 'support@softpolli.com'}`" class="text-slate-400 hover:text-brand text-xs transition">
                      {{ settings.support_email || 'support@softpolli.com' }}
                    </a>
                  </dd>
                </div>
              </div>

              <div class="flex items-start gap-3.5">
                <i class="fa-regular fa-clock text-brand mt-1 w-4 text-center shrink-0"></i>
                <div>
                  <dt class="text-xs font-semibold uppercase tracking-wider text-slate-400">Hours</dt>
                  <dd class="text-slate-300 mt-0.5 text-xs">
                    {{ settings.business_hours || 'Sat to Thursday: 8:00 AM – 7:00 PM' }}
                  </dd>
                </div>
              </div>
            </dl>
          </div>

          <!-- Right: Contact Form (7 cols) -->
          <div class="lg:col-span-7">
            <QuickContactForm />
          </div>
        </div>
      </div>
    </section>
  </MainLayout>
</template>

<script setup>
import { computed } from 'vue';
import { Link, usePage } from '@inertiajs/vue3';
import MainLayout from '@/Layouts/MainLayout.vue';
import MetaHead from '@/Components/MetaHead.vue';
import HeroSlider from '@/Components/HeroSlider.vue';
import QuickContactForm from '@/Components/QuickContactForm.vue';
import TeamSlider from '@/Components/TeamSlider.vue';
import TestimonialDeck from '@/Components/TestimonialDeck.vue';
import { sanitizeHtml } from '@/Utils/sanitize';

const props = defineProps({
  products: Array,
  services: Array,
  projects: Array,
  teamMembers: Array,
  testimonials: Array,
  faqs: Array,
});

const page = usePage();
const settings = computed(() => page.props.settings || {});
const marqueeProducts = computed(() => {
  const list = props.products || [];
  return list.length > 0 ? [...list, ...list] : [];
});

function cleanPhone(phone) {
  if (!phone) return '';
  return phone.replace(/[^0-9+]/g, '');
}
</script>

<style scoped>
@keyframes products-marquee {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}

.products-marquee-track {
  animation: products-marquee 35s linear infinite;
}

.products-marquee:hover .products-marquee-track {
  animation-play-state: paused;
}
</style>
