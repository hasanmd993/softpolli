<template>
  <div
    class="relative"
    @mouseenter="pauseAutoplay"
    @mouseleave="startAutoplay"
  >
    <div
      ref="trackRef"
      class="flex gap-6 overflow-x-auto snap-x snap-mandatory scroll-smooth [scrollbar-width:none] [-ms-overflow-style:none] [&::-webkit-scrollbar]:hidden"
    >
      <article
        v-for="(item, idx) in displayTestimonials"
        :key="item.id || idx"
        class="snap-start shrink-0 w-full md:w-[calc(50%-12px)] lg:w-[calc(33.333%-16px)] bg-white rounded-xl border border-slate-200 p-7 flex flex-col justify-between"
      >
        <blockquote class="text-slate-700 text-sm leading-relaxed prose prose-slate prose-sm max-w-none [&_p]:mb-2">
          <div v-html="sanitizeHtml(item.quote)"></div>
        </blockquote>

        <div class="mt-6 pt-5 border-t border-slate-100 flex items-center gap-3.5">
          <img
            :src="item.src || '/images/t1.jpg'"
            :alt="item.name"
            class="w-10 h-10 rounded-full object-cover bg-slate-100 border border-slate-200 shrink-0"
            @error="onImageError"
          />
          <div class="min-w-0">
            <h4 class="font-bold text-sm text-navy-950 truncate">{{ item.name }}</h4>
            <p class="text-xs text-slate-500 truncate">
              {{ item.designation }}<span v-if="item.company"> &middot; {{ item.company }}</span>
            </p>
          </div>
        </div>
      </article>
    </div>

    <div v-if="displayTestimonials.length > 1" class="flex items-center justify-end gap-2 mt-6">
      <button
        type="button"
        @click="scrollTrack('prev')"
        class="w-9 h-9 rounded-lg border border-slate-200 bg-white hover:border-brand hover:text-brand text-navy-900 transition grid place-items-center text-xs cursor-pointer"
        aria-label="Previous testimonial"
      >
        <i class="fa-solid fa-arrow-left"></i>
      </button>
      <button
        type="button"
        @click="scrollTrack('next')"
        class="w-9 h-9 rounded-lg border border-slate-200 bg-white hover:border-brand hover:text-brand text-navy-900 transition grid place-items-center text-xs cursor-pointer"
        aria-label="Next testimonial"
      >
        <i class="fa-solid fa-arrow-right"></i>
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { sanitizeHtml } from '@/Utils/sanitize';

const props = defineProps({
  testimonials: {
    type: Array,
    required: true,
    default: () => [],
  },
});

const trackRef = ref(null);
let autoplayTimer = null;

const displayTestimonials = computed(() => {
  if (!props.testimonials || props.testimonials.length === 0) {
    return [
      {
        name: 'Valued Client',
        designation: 'Operations Director',
        company: 'Partner Organization',
        quote: 'SoftPolli delivered our system on schedule with dependable post-launch support.',
        src: '/images/t1.jpg',
      },
    ];
  }
  return props.testimonials;
});

function scrollTrack(direction) {
  const track = trackRef.value;
  if (!track || track.scrollWidth <= track.clientWidth + 8) return;

  const firstCard = track.firstElementChild;
  const step = firstCard ? firstCard.clientWidth + 24 : track.clientWidth;

  if (direction === 'next') {
    if (track.scrollLeft + track.clientWidth >= track.scrollWidth - 8) {
      track.scrollTo({ left: 0, behavior: 'smooth' });
    } else {
      track.scrollBy({ left: step, behavior: 'smooth' });
    }
  } else {
    if (track.scrollLeft <= 8) {
      track.scrollTo({ left: track.scrollWidth, behavior: 'smooth' });
    } else {
      track.scrollBy({ left: -step, behavior: 'smooth' });
    }
  }
}

function startAutoplay() {
  pauseAutoplay();
  autoplayTimer = setInterval(() => {
    scrollTrack('next');
  }, 6000);
}

function pauseAutoplay() {
  if (autoplayTimer) {
    clearInterval(autoplayTimer);
    autoplayTimer = null;
  }
}

function onImageError(e) {
  e.target.src = '/images/t1.jpg';
}

onMounted(() => {
  startAutoplay();
});

onUnmounted(() => {
  pauseAutoplay();
});
</script>
