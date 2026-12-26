<template>
  <div class="scroll-smooth">
    <!-- Section Accueil -->
    <section id="home" class="hero">
      <!-- Content -->
      <div class="hero-content">
        <!-- Badge disponible -->
        <div class="hero-badge reveal" style="--delay: 0ms">
          <span class="hero-badge__dot"></span>
          {{ t("home.available") }} · {{ t("cii.badge") }}
        </div>

        <!-- Terminal -->
        <div class="hero-terminal reveal" style="--delay: 150ms">
          <span class="hero-terminal__prompt">~/killian</span>
          <span class="hero-terminal__separator"> ❯ </span>
          <span class="hero-terminal__cmd">{{ terminalText }}</span>
          <span class="hero-terminal__cursor" :class="{ blink: terminalDone }"
            >▋</span
          >
        </div>

        <!-- Nom -->
        <h1 class="hero-name reveal reveal--no-fade" style="--delay: 300ms">
          Killian<br class="sm:hidden" />
          <span class="hero-name__last"> Challeau</span>
          <span class="hero-name__role">{{ t("home.role") }}</span>
        </h1>

        <!-- Subtitle typewriter -->
        <div class="hero-subtitle reveal" style="--delay: 500ms">
          <span class="hero-subtitle__text">{{ typewriterText }}</span>
          <span class="hero-subtitle__cursor">|</span>
        </div>

        <!-- CTAs -->
        <div class="hero-ctas reveal" style="--delay: 700ms">
          <a
            href="#projects"
            @click.prevent="scrollToSection('projects')"
            class="hero-btn hero-btn--primary"
          >
            <Icon name="fa6-solid:lightbulb" class="mr-2" />{{ t("home.cta.projects") }}
          </a>
          <a
            href="#contact"
            @click.prevent="scrollToSection('contact')"
            class="hero-btn hero-btn--secondary"
          >
            <Icon name="fa6-solid:envelope" class="mr-2" />{{ t("home.cta.contact") }}
          </a>
        </div>

        <!-- Socials -->
        <div class="hero-socials reveal" style="--delay: 900ms">
          <a
            href="https://www.linkedin.com/in/killian-challeau"
            target="_blank"
            rel="noopener"
            class="hero-social"
            aria-label="LinkedIn"
          >
            <Icon name="fa6-brands:linkedin" />
          </a>
          <a
            href="https://github.com/kilalo"
            target="_blank"
            rel="noopener"
            class="hero-social"
            aria-label="GitHub"
          >
            <Icon name="fa6-brands:github" />
          </a>
        </div>
      </div>

      <!-- Scroll indicator -->
      <div class="hero-scroll reveal" style="--delay: 1100ms">
        <div class="hero-scroll__mouse">
          <div class="hero-scroll__dot"></div>
        </div>
        <span class="hero-scroll__label">Scroll</span>
      </div>
    </section>

    <!-- Section Projets -->
    <section id="projects" class="s-section">
      <div class="container mx-auto px-4">
        <div class="s-header scroll-reveal">
          <span class="s-label">01 // {{ t("projects.title") }}</span>
          <h2 class="s-title">{{ t("projects.title") }}</h2>
        </div>

        <div class="projects-grid">
          <div
            v-for="(project, index) in projects"
            :key="project.id"
            class="project-card scroll-reveal"
            :style="{ '--reveal-delay': `${index * 80}ms` }"
          >
            <div class="project-card__img">
              <img
                :src="project.img"
                :alt="t('projects.imgAlt', { title: project.title })"
                width="800"
                height="520"
                loading="lazy"
                decoding="async"
              />
              <div class="project-card__img-overlay"></div>
            </div>
            <div class="project-card__body">
              <div class="project-card__meta">
                <span class="project-card__date">{{ project.date }}</span>
                <span class="project-card__role">{{ project.role }}</span>
              </div>
              <h3 class="project-card__title">{{ project.title }}</h3>
              <p class="project-card__desc">{{ project.description }}</p>
              <div class="project-card__techs">
                <span
                  v-for="tech in project.technologies.slice(0, 4)"
                  :key="tech"
                  class="tech-badge"
                  >{{ tech }}</span
                >
                <span
                  v-if="project.technologies.length > 4"
                  class="tech-badge tech-badge--more"
                  >+{{ project.technologies.length - 4 }}</span
                >
              </div>
              <div class="project-card__actions">
                <a
                  v-if="project.link"
                  :href="project.link"
                  target="_blank"
                  rel="noopener"
                  class="p-btn p-btn--primary"
                >
                  <Icon name="fa6-solid:link" />{{ t("projects.access") }}
                </a>
                <span v-else-if="!project.prod" class="p-btn p-btn--warn">
                  <Icon name="fa6-solid:wrench" />{{ t("projects.notDeployed") }}
                </span>
                <span v-else class="p-btn p-btn--muted">
                  <Icon name="fa6-solid:lock" />{{ t("projects.private") }}
                </span>
                <button
                  v-if="project.more"
                  type="button"
                  @click="showProject(project)"
                  class="p-btn p-btn--ghost"
                >
                  {{ t("projects.viewMore") }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Modal -->
      <Transition name="modal">
        <div
          v-if="selectedProject"
          @click="selectedProject = null"
          @keydown.tab="trapFocus"
          class="modal-overlay"
        >
          <div
            @click.stop
            class="modal-box"
            role="dialog"
            aria-modal="true"
            aria-labelledby="project-modal-title"
          >
            <button
              ref="modalCloseBtn"
              type="button"
              @click="selectedProject = null"
              class="modal-close"
              :aria-label="t('projects.close')"
            >
              <Icon name="fa6-solid:xmark" />
            </button>
            <span class="modal-role">{{ selectedProject.role }}</span>
            <h3 id="project-modal-title" class="modal-title">{{ selectedProject.title }}</h3>
            <p class="modal-date">{{ selectedProject.date }}</p>
            <p class="modal-desc">{{ selectedProject.description }}</p>
            <ul v-if="selectedProject.more" class="modal-more">
              <li v-for="(item, i) in selectedProject.more" :key="i">
                <Icon name="fa6-solid:chevron-right" class="text-teal-500 text-xs mr-2" />{{ item }}
              </li>
            </ul>
            <div class="modal-techs">
              <span
                v-for="tech in selectedProject.technologies"
                :key="tech"
                class="tech-badge"
                >{{ tech }}</span
              >
            </div>
            <button
              @click="selectedProject = null"
              class="p-btn p-btn--primary w-full justify-center mt-2"
            >
              {{ t("projects.close") }}
            </button>
          </div>
        </div>
      </Transition>
    </section>

    <!-- Section Expérience -->
    <section id="experience" class="s-section s-section--alt">
      <div class="container mx-auto px-4">
        <div class="s-header scroll-reveal">
          <span class="s-label">02 // {{ t("experience.title") }}</span>
          <h2 class="s-title">{{ t("experience.title") }}</h2>
        </div>

        <div class="timeline">
          <div
            v-for="(item, index) in timeline"
            :key="item.company"
            class="tl-item scroll-reveal"
            :class="index % 2 === 0 ? 'tl-left' : 'tl-right'"
            :style="{ '--reveal-delay': `${index * 120}ms` }"
          >
            <div
              class="tl-dot"
              :class="{ 'tl-dot--active': item.current }"
            ></div>
            <div class="tl-card">
              <div class="tl-card__top">
                <div class="tl-name-wrap">
                  <span class="tl-company">{{ item.company }}</span>
                  <a
                    v-if="item.link"
                    :href="item.link"
                    target="_blank"
                    rel="noopener"
                    class="tl-link-icon"
                    @click.stop
                  >
                    <Icon name="fa6-solid:arrow-up-right-from-square" />
                  </a>
                  <span
                    v-if="item.current"
                    class="tl-badge tl-badge--current"
                    >{{ t("experience.current") }}</span
                  >
                  <span v-if="item.type" class="tl-badge tl-badge--type">{{
                    item.type
                  }}</span>
                </div>
                <span class="tl-period">{{ item.period }}</span>
              </div>
              <p class="tl-role">{{ item.role }}</p>
              <p class="tl-desc">{{ item.desc }}</p>
              <div class="tl-tags">
                <span v-for="tag in item.tags" :key="tag" class="tech-badge">{{
                  tag
                }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section Compétences -->
    <section id="skills" class="s-section">
      <div class="container mx-auto px-4">
        <div class="s-header scroll-reveal">
          <span class="s-label">03 // {{ t("skills.title") }}</span>
          <h2 class="s-title">{{ t("skills.title") }}</h2>
        </div>

        <!-- Stats -->
        <div class="stats-row">
          <div class="stat scroll-reveal" style="--reveal-delay: 0ms">
            <span class="stat__value">{{ animatedYears }}+</span>
            <span class="stat__label">{{ t("skills.stats.years") }}</span>
          </div>
          <div
            class="stat-sep scroll-reveal"
            style="--reveal-delay: 100ms"
          ></div>
          <div class="stat scroll-reveal" style="--reveal-delay: 150ms">
            <span class="stat__value">{{ animatedProjects }}+</span>
            <span class="stat__label">{{ t("skills.stats.projects") }}</span>
          </div>
          <div
            class="stat-sep scroll-reveal"
            style="--reveal-delay: 250ms"
          ></div>
          <div class="stat scroll-reveal" style="--reveal-delay: 300ms">
            <span class="stat__value">{{ animatedTechs }}+</span>
            <span class="stat__label">{{ t("skills.stats.techs") }}</span>
          </div>
        </div>

        <!-- AI Feature Card -->
        <div class="ai-card scroll-reveal" style="--reveal-delay: 100ms">
          <div class="ai-card__glow"></div>
          <div class="ai-card__content">
            <div class="ai-card__header">
              <span class="ai-card__icon">✦</span>
              <span class="ai-card__label">{{ t("skills.ai.label") }}</span>
            </div>
            <h3 class="ai-card__title">{{ t("skills.ai.title") }}</h3>
            <p class="ai-card__desc">{{ t("skills.ai.description") }}</p>
            <div class="ai-card__tags">
              <span v-for="tag in aiTags" :key="tag" class="ai-tag">{{
                tag
              }}</span>
            </div>
          </div>
        </div>

        <div class="skills-grid">
          <p class="skills-desc scroll-reveal" style="--reveal-delay: 100ms">
            {{ t("skills.description") }}
          </p>
          <div
            class="tagcloud-wrap scroll-reveal"
            style="--reveal-delay: 200ms"
          >
            <SkillSphere :tags="sphereTags" />
          </div>
        </div>
      </div>
    </section>

    <!-- Section CV -->
    <section id="resume" class="s-section">
      <div class="container mx-auto px-4">
        <div class="s-header scroll-reveal">
          <span class="s-label">04 // {{ t("resume.title") }}</span>
          <h2 class="s-title">{{ t("resume.title") }}</h2>
        </div>

        <div class="resume-grid">
          <a
            href="/CV_2026.pdf"
            target="_blank"
            rel="noopener"
            class="resume-card scroll-reveal"
            style="--reveal-delay: 100ms"
          >
            <div class="resume-card__icon">
              <Icon name="fa6-solid:file-pdf" />
            </div>
            <div>
              <p class="resume-card__title">PDF</p>
              <p class="resume-card__sub">{{ t("resume.downloadPdf") }}</p>
            </div>
            <Icon name="fa6-solid:arrow-down" class="resume-card__arrow" />
          </a>
          <a
            href="https://resume.kilalo.io"
            target="_blank"
            rel="noopener"
            class="resume-card scroll-reveal"
            style="--reveal-delay: 200ms"
          >
            <div class="resume-card__icon">
              <Icon name="fa6-solid:globe" />
            </div>
            <div>
              <p class="resume-card__title">Web</p>
              <p class="resume-card__sub">{{ t("resume.viewOnline") }}</p>
            </div>
            <Icon name="fa6-solid:arrow-up-right-from-square" class="resume-card__arrow" />
          </a>
        </div>
      </div>
    </section>

    <!-- Section Contact -->
    <section id="contact" class="s-section s-section--alt">
      <div class="container mx-auto px-4">
        <div class="s-header scroll-reveal">
          <span class="s-label">05 // {{ t("contact.title") }}</span>
          <h2 class="s-title">{{ t("contact.title") }}</h2>
        </div>

        <div class="contact-wrap scroll-reveal" style="--reveal-delay: 100ms">
          <p class="contact-desc">{{ t("contact.description") }}</p>
          <div class="cii-card">
            <Icon name="fa6-solid:certificate" class="cii-card__icon" />
            <div>
              <h3 class="cii-card__title">{{ t("cii.title") }}</h3>
              <p class="cii-card__text">{{ t("cii.text") }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="contact-form">
            <input
              v-model="form.website"
              type="text"
              name="website"
              class="hp-field"
              tabindex="-1"
              autocomplete="off"
              aria-hidden="true"
            />
            <div class="contact-form__row">
              <div class="form-field">
                <input
                  v-model="form.name"
                  :aria-label="t('contact.form.name')"
                  type="text"
                  :placeholder="t('contact.form.name')"
                  required
                />
              </div>
              <div class="form-field">
                <input
                  v-model="form.email"
                  :aria-label="t('contact.form.email')"
                  type="email"
                  :placeholder="t('contact.form.email')"
                  required
                />
              </div>
            </div>
            <div class="form-field">
              <input
                v-model="form.subject"
                :aria-label="t('contact.form.subject')"
                type="text"
                :placeholder="t('contact.form.subject')"
                required
              />
            </div>
            <div class="form-field">
              <textarea
                v-model="form.content"
                :aria-label="t('contact.form.message')"
                :placeholder="t('contact.form.message')"
                required
                rows="5"
                maxlength="1500"
              ></textarea>
            </div>
            <button
              type="submit"
              :disabled="isSubmitting"
              class="p-btn p-btn--primary w-full justify-center"
            >
              <Icon name="fa6-solid:paper-plane" class="mr-2" />
              {{
                isSubmitting
                  ? t("contact.form.sending")
                  : t("contact.form.send")
              }}
            </button>
          </form>
        </div>
      </div>

      <!-- Notification -->
      <Transition name="notif">
        <div
          v-if="notification"
          class="notif"
          :class="`notif--${notification.type}`"
        >
          <Icon
            :name="
              notification.type === 'success'
                ? 'fa6-solid:circle-check'
                : 'fa6-solid:circle-exclamation'
            "
          />
          {{ notification.message }}
        </div>
      </Transition>
    </section>
  </div>
</template>

<script setup lang="ts">
interface Project {
  id: number;
  title: string;
  description: string;
  img: string;
  date: string;
  technologies: string[];
  role: string;
  link?: string;
  prod: boolean;
  more?: string[];
}

interface Notification {
  type: "success" | "error";
  message: string;
}

interface ContactForm {
  name: string;
  email: string;
  subject: string;
  content: string;
  website: string;
}

const { t, locale } = useI18n();
const { projects } = useProjects();

// Animated counters
const STATS = { years: 10, projects: 30, techs: 20 };
const animatedYears = ref(STATS.years);
const animatedProjects = ref(STATS.projects);
const animatedTechs = ref(STATS.techs);

const animateCounter = (target: Ref<number>, to: number, duration = 1400) => {
  const start = Date.now();
  const tick = () => {
    const elapsed = Date.now() - start;
    const progress = Math.min(elapsed / duration, 1);
    const eased = 1 - Math.pow(1 - progress, 3);
    target.value = Math.round(eased * to);
    if (progress < 1) requestAnimationFrame(tick);
  };
  requestAnimationFrame(tick);
};

// Timeline
interface TimelineItem {
  period: string;
  company: string;
  type: string;
  role: string;
  desc: string;
  tags: string[];
  link?: string;
  current: boolean;
}

const timeline = computed<TimelineItem[]>(() => [
  {
    period:
      locale.value === "fr" ? "Avr. 2024 — Présent" : "Apr. 2024 — Present",
    company: "CircularPlace",
    type: "Freelance",
    role: "Lead Tech · Full Stack Dev",
    desc: t("experience.circularplace"),
    tags: ["NestJS", "Vue.js", "Docker", "Stripe", "Zitadel", "GitHub Actions"],
    link: "https://circularplace.fr",
    current: true,
  },
  {
    period:
      locale.value === "fr" ? "Oct. 2022 — Déc. 2023" : "Oct. 2022 — Dec. 2023",
    company: "CAPENCY",
    type: "Freelance",
    role: "Lead Tech · Full Stack Dev",
    desc: t("experience.capency"),
    tags: [
      "Angular",
      "MongoDB",
      "Salesforce",
      "Google Wallet",
      "GitHub Actions",
    ],
    current: false,
  },
  {
    period:
      locale.value === "fr"
        ? "Sept. 2021 — Juil. 2022"
        : "Sep. 2021 — Jul. 2022",
    company: "TRACTR",
    type: "CDI",
    role: "Full Stack Developer",
    desc: t("experience.tractr"),
    tags: ["NestJS", "Angular", "AWS", "Nx", "TypeScript"],
    link: "https://tractr.net",
    current: false,
  },
  {
    period:
      locale.value === "fr" ? "Nov. 2020 — Juin 2021" : "Nov. 2020 — Jun. 2021",
    company: "Hmonster Sàrl",
    type: "Freelance",
    role: "Full Stack Developer",
    desc: t("experience.hmonster"),
    tags: ["Laravel", "Docker", "Bootstrap", "Stripe", "PHP"],
    link: "https://www.hguitare.com/",
    current: false,
  },
  {
    period:
      locale.value === "fr" ? "Mai 2018 — Sept. 2020" : "May 2018 — Sep. 2020",
    company: "Monkey Monk",
    type: "CDI",
    role: "Full Stack Developer",
    desc: t("experience.monkeymonk"),
    tags: ["Symfony", "Vue.js", "Docker", "REST", "Agile"],
    link: "https://sports-village.com",
    current: false,
  },
  {
    period: "2015 — 2017",
    company: locale.value === "fr" ? "Débuts professionnels" : "Early Career",
    type: locale.value === "fr" ? "Stage / Alternance" : "Internship",
    role: "CGI · BPACA · APESA",
    desc: t("experience.early"),
    tags: [".NET", "Symfony", "PHP", "Visual Basic", "SQL"],
    current: false,
  },
]);

// Hero
const terminalText = ref("");
const terminalDone = ref(false);
const typewriterText = ref("");

const typewriterPhrases = computed(() =>
  locale.value === "fr"
    ? [
        "Full Stack Engineer",
        "Développeur Freelance",
        "10+ ans d'expérience",
        "Architecte Web",
      ]
    : [
        "Full Stack Engineer",
        "Freelance Developer",
        "10+ years experience",
        "Web Architect",
      ],
);
typewriterText.value = typewriterPhrases.value[0];

const typeInto = async (target: Ref<string>, text: string, speed = 55) => {
  target.value = "";
  for (const char of text) {
    target.value += char;
    await new Promise((r) => setTimeout(r, speed));
  }
};

const eraseFrom = async (target: Ref<string>, speed = 30) => {
  while (target.value.length > 0) {
    target.value = target.value.slice(0, -1);
    await new Promise((r) => setTimeout(r, speed));
  }
};

// The first phrase is already rendered server-side: start by erasing it
const runTypewriter = async () => {
  let i = 0;
  while (true) {
    if (i > 0 || typewriterText.value !== typewriterPhrases.value[0]) {
      await typeInto(typewriterText, typewriterPhrases.value[i]);
    }
    await new Promise((r) => setTimeout(r, 2200));
    await eraseFrom(typewriterText);
    await new Promise((r) => setTimeout(r, 400));
    i = (i + 1) % typewriterPhrases.value.length;
  }
};

const runTerminal = async () => {
  await typeInto(terminalText, "init()", 80);
  terminalDone.value = true;
};

const scrollToSection = (id: string) => {
  const el = document.getElementById(id);
  if (el) window.scrollTo({ top: el.offsetTop - 64, behavior: "smooth" });
};

const selectedProject = ref<Project | null>(null);
const notification = ref<Notification | null>(null);
const form = ref<ContactForm>({
  name: "",
  email: "",
  subject: "",
  content: "",
  website: "",
});

const aiTags = [
  "Claude API",
  "MCP",
  "LangChain",
  "RAG",
  "Agents",
  "Tool Use",
  "OpenAI",
  "Cursor",
  "Prompt Eng.",
];

const sphereTags = [
  { label: "TypeScript" },
  { label: "Vue" },
  { label: "Nuxt" },
  { label: "React" },
  { label: "Node" },
  { label: "Nest" },
  { label: "Laravel" },
  { label: "Symfony" },
  { label: "Docker" },
  { label: "AWS" },
  { label: "Git" },
  { label: "MySQL" },
  { label: "MongoDB" },
  { label: "REST" },
  { label: "Linux" },
  { label: "Angular" },
  { label: "SASS" },
  { label: "Nginx" },
  { label: "Java" },
  { label: "Claude API", ai: true },
  { label: "MCP", ai: true },
  { label: "LangChain", ai: true },
  { label: "RAG", ai: true },
  { label: "Agents", ai: true },
  { label: "OpenAI", ai: true },
];

const showProject = (project: Project): void => {
  selectedProject.value = project;
};

// Modal: close with Escape, lock page scroll, keep and restore keyboard focus
const modalCloseBtn = ref<HTMLButtonElement | null>(null);
let modalOpener: HTMLElement | null = null;

const onModalKeydown = (e: KeyboardEvent): void => {
  if (e.key === "Escape") selectedProject.value = null;
};

const trapFocus = (e: KeyboardEvent): void => {
  const buttons = (e.currentTarget as HTMLElement).querySelectorAll("button");
  const first = buttons[0];
  const last = buttons[buttons.length - 1];
  if (e.shiftKey && document.activeElement === first) {
    e.preventDefault();
    last.focus();
  } else if (!e.shiftKey && document.activeElement === last) {
    e.preventDefault();
    first.focus();
  }
};

const releaseModal = (): void => {
  document.removeEventListener("keydown", onModalKeydown);
  document.documentElement.style.overflow = "";
};

watch(selectedProject, async (project) => {
  if (project) {
    modalOpener = document.activeElement as HTMLElement | null;
    document.addEventListener("keydown", onModalKeydown);
    document.documentElement.style.overflow = "hidden";
    await nextTick();
    modalCloseBtn.value?.focus();
  } else {
    releaseModal();
    modalOpener?.focus({ preventScroll: true });
  }
});

onBeforeUnmount(releaseModal);

const isSubmitting = ref(false);

const submitForm = async (): Promise<void> => {
  if (isSubmitting.value) return;
  isSubmitting.value = true;

  try {
    await $fetch("/api/contact", {
      method: "POST",
      body: form.value,
    });
    notification.value = {
      type: "success",
      message: t("contact.form.success"),
    };
    form.value = { name: "", email: "", subject: "", content: "", website: "" };
  } catch {
    notification.value = {
      type: "error",
      message: t("contact.form.error"),
    };
  } finally {
    isSubmitting.value = false;
    setTimeout(() => {
      notification.value = null;
    }, 3000);
  }
};

// SEO
const seoTitle = computed(() => t("seo.title"));
const seoDescription = computed(() => t("seo.description"));
const ogImage = "https://kilalo.io/kilalo-project.jpg";

// canonical, hreflang, og:locale and html lang come from useLocaleHead() in the layout
useSeoMeta({
  title: seoTitle,
  ogTitle: seoTitle,
  description: seoDescription,
  ogDescription: seoDescription,
  ogImage,
  ogImageAlt: seoTitle,
  ogType: "website",
  ogSiteName: "Killian Challeau",
  twitterCard: "summary_large_image",
  twitterTitle: seoTitle,
  twitterDescription: seoDescription,
  twitterImage: ogImage,
  robots: "index, follow, max-image-preview:large",
});

const siteUrl = "https://kilalo.io";
const pageUrl = computed(() =>
  locale.value === "fr" ? `${siteUrl}/` : `${siteUrl}/${locale.value}`,
);

useHead({
  script: [
    {
      key: "ld-json",
      type: "application/ld+json",
      innerHTML: computed(() =>
        JSON.stringify({
          "@context": "https://schema.org",
          "@graph": [
            {
              "@type": "Person",
              "@id": `${siteUrl}/#person`,
              name: "Killian Challeau",
              alternateName: "Kilalo",
              url: siteUrl,
              image: ogImage,
              jobTitle: t("seo.jobTitle"),
              description: seoDescription.value,
              address: {
                "@type": "PostalAddress",
                addressLocality: "Bordeaux",
                addressRegion: "Nouvelle-Aquitaine",
                addressCountry: "FR",
              },
              knowsLanguage: ["fr", "en"],
              sameAs: [
                "https://www.linkedin.com/in/killian-challeau",
                "https://github.com/kilalo",
                "https://resume.kilalo.io",
              ],
              knowsAbout: sphereTags.map((tag) => tag.label),
            },
            {
              "@type": "ProfessionalService",
              "@id": `${siteUrl}/#service`,
              name: t("seo.serviceName"),
              url: pageUrl.value,
              image: ogImage,
              description: seoDescription.value,
              founder: { "@id": `${siteUrl}/#person` },
              address: {
                "@type": "PostalAddress",
                addressLocality: "Bordeaux",
                addressCountry: "FR",
              },
              areaServed: [
                { "@type": "City", name: "Bordeaux" },
                { "@type": "Country", name: "France" },
              ],
              priceRange: "€€",
            },
            {
              "@type": "WebSite",
              "@id": `${siteUrl}/#website`,
              name: "Killian Challeau",
              url: siteUrl,
              inLanguage: ["fr-FR", "en-GB"],
              publisher: { "@id": `${siteUrl}/#person` },
            },
            {
              "@type": "ItemList",
              name: t("projects.title"),
              itemListElement: projects.value.map((project, i) => ({
                "@type": "ListItem",
                position: i + 1,
                item: {
                  "@type": "CreativeWork",
                  name: project.title,
                  description: project.description,
                  image: `${siteUrl}${project.img}`,
                  ...(project.link ? { url: project.link } : {}),
                  creator: { "@id": `${siteUrl}/#person` },
                },
              })),
            },
          ],
        }),
      ),
    },
  ],
});

onMounted(async () => {
  if (process.client) {
    // Hero
    setTimeout(() => runTerminal(), 300);
    setTimeout(() => runTypewriter(), 900);

    // Animated counters
    const statsEl = document.querySelector(".stats-row");
    if (statsEl) {
      const counterObserver = new IntersectionObserver(
        (entries) => {
          if (entries[0].isIntersecting) {
            animateCounter(animatedYears, STATS.years);
            animateCounter(animatedProjects, STATS.projects);
            animateCounter(animatedTechs, STATS.techs);
            counterObserver.disconnect();
          }
        },
        { threshold: 0.5 },
      );
      counterObserver.observe(statsEl);
    }

    // Scroll reveal
    const revealObserver = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add("is-visible");
            revealObserver.unobserve(entry.target);
          }
        });
      },
      { threshold: 0.12 },
    );
    nextTick(() => {
      document
        .querySelectorAll(".scroll-reveal")
        .forEach((el) => revealObserver.observe(el));
    });
  }
});
</script>

<style scoped>
/* ===================== HERO ===================== */
.hero {
  position: relative;
  height: 100svh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: transparent;
}

/* Content */
.hero-content {
  position: relative;
  z-index: 10;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 0 1.5rem;
  gap: 1.5rem;
  padding-top: 64px;
}

/* Reveal animation */
.reveal {
  animation: heroReveal 0.7s ease both;
  animation-delay: var(--delay, 0ms);
}
/* The h1 is the LCP element: slide it in without hiding it */
.reveal--no-fade {
  animation-name: heroSlide;
}
@keyframes heroReveal {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
}
@keyframes heroSlide {
  from {
    transform: translateY(24px);
  }
}
@media (prefers-reduced-motion: reduce) {
  .reveal {
    animation: none;
  }
}

/* Badge */
.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 14px 6px 10px;
  background: rgba(20, 184, 166, 0.08);
  border: 1px solid rgba(20, 184, 166, 0.25);
  border-radius: 100px;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.04em;
  color: rgb(94, 234, 212);
  text-transform: uppercase;
}
.hero-badge__dot {
  width: 7px;
  height: 7px;
  background: #10b981;
  border-radius: 50%;
  box-shadow: 0 0 6px #10b981;
  animation: pulse 2s ease-in-out infinite;
}
@keyframes pulse {
  0%,
  100% {
    opacity: 1;
    box-shadow: 0 0 6px #10b981;
  }
  50% {
    opacity: 0.6;
    box-shadow: 0 0 12px #10b981;
  }
}

/* Terminal */
.hero-terminal {
  font-family: "Courier New", monospace;
  font-size: clamp(13px, 2vw, 15px);
  color: rgba(148, 163, 184, 0.7);
  display: flex;
  align-items: center;
  gap: 2px;
}
.hero-terminal__prompt {
  color: #64748b;
}
.hero-terminal__separator {
  color: #14b8a6;
  margin: 0 2px;
}
.hero-terminal__cmd {
  color: rgb(167, 243, 208);
}
.hero-terminal__cursor {
  color: #14b8a6;
  font-weight: 300;
  opacity: 0;
}
.hero-terminal__cursor.blink {
  animation: blink 1.1s step-end infinite;
}
@keyframes blink {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0;
  }
}

/* Nom */
.hero-name {
  font-size: clamp(3rem, 10vw, 7.5rem);
  font-weight: 800;
  line-height: 1.05;
  letter-spacing: -0.03em;
  background: linear-gradient(
    135deg,
    #ffffff 0%,
    #e2e8f0 40%,
    #5eead4 75%,
    #14b8a6 100%
  );
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.hero-name__last {
  white-space: nowrap;
}
.hero-name__role {
  display: block;
  margin-top: 1rem;
  font-size: clamp(0.85rem, 2.2vw, 1.05rem);
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  line-height: 1.4;
  -webkit-text-fill-color: #5eead4;
  color: #5eead4;
}

/* Subtitle typewriter */
.hero-subtitle {
  font-size: clamp(1.1rem, 3.5vw, 1.6rem);
  font-weight: 500;
  color: rgba(148, 163, 184, 0.85);
  height: 2rem;
  display: flex;
  align-items: center;
  gap: 2px;
}
.hero-subtitle__cursor {
  color: #14b8a6;
  animation: blink 1s step-end infinite;
  font-weight: 300;
  margin-left: 1px;
}

/* CTAs */
.hero-ctas {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  justify-content: center;
}
.hero-btn {
  display: inline-flex;
  align-items: center;
  padding: 12px 24px;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 600;
  transition: all 0.25s ease;
  cursor: pointer;
}
.hero-btn--primary {
  background: linear-gradient(135deg, #14b8a6, #0d9488);
  color: #fff;
  box-shadow: 0 4px 24px rgba(20, 184, 166, 0.3);
}
.hero-btn--primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 32px rgba(20, 184, 166, 0.45);
}
.hero-btn--secondary {
  background: rgba(255, 255, 255, 0.04);
  color: rgba(226, 232, 240, 0.85);
  border: 1px solid rgba(255, 255, 255, 0.1);
}
.hero-btn--secondary:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(20, 184, 166, 0.4);
  color: #fff;
  transform: translateY(-2px);
}

/* Socials */
.hero-socials {
  display: flex;
  gap: 10px;
}
.hero-social {
  width: 38px;
  height: 38px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  background: rgba(255, 255, 255, 0.03);
  color: rgba(148, 163, 184, 0.7);
  font-size: 15px;
  transition: all 0.2s ease;
}
.hero-social:hover {
  border-color: rgba(20, 184, 166, 0.4);
  color: #14b8a6;
  background: rgba(20, 184, 166, 0.08);
  transform: translateY(-2px);
}

/* Scroll indicator */
.hero-scroll {
  position: absolute;
  bottom: 28px;
  left: 0;
  right: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  z-index: 10;
}
.hero-scroll__mouse {
  width: 22px;
  height: 34px;
  border: 2px solid rgba(148, 163, 184, 0.3);
  border-radius: 11px;
  display: flex;
  justify-content: center;
  padding-top: 5px;
}
.hero-scroll__dot {
  width: 3px;
  height: 6px;
  background: #14b8a6;
  border-radius: 2px;
  animation: scrollDot 2s ease-in-out infinite;
}
@keyframes scrollDot {
  0% {
    opacity: 1;
    transform: translateY(0);
  }
  80% {
    opacity: 0;
    transform: translateY(10px);
  }
  100% {
    opacity: 0;
    transform: translateY(0);
  }
}
.hero-scroll__label {
  font-size: 10px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(148, 163, 184, 0.4);
}

/* ===================== SCROLL REVEAL ===================== */
.scroll-reveal {
  opacity: 0;
  transform: translateY(28px);
  transition:
    opacity 0.65s ease,
    transform 0.65s ease;
  transition-delay: var(--reveal-delay, 0ms);
}
.scroll-reveal.is-visible {
  opacity: 1;
  transform: translateY(0);
}

/* ===================== SECTIONS COMMUNES ===================== */
.s-section {
  padding: 7rem 0;
  position: relative;
  background: transparent;
}
.s-section--alt {
  background: transparent;
}

.s-header {
  text-align: center;
  margin-bottom: 4rem;
}
.s-label {
  display: inline-block;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: #14b8a6;
  margin-bottom: 0.75rem;
  opacity: 0.8;
}
.s-title {
  font-size: clamp(2.5rem, 6vw, 4.5rem);
  font-weight: 800;
  letter-spacing: -0.02em;
  background: linear-gradient(135deg, #ffffff 0%, #94a3b8 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* ===================== PROJETS ===================== */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
}

.project-card {
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.07);
  border-radius: 16px;
  overflow: hidden;
  transition:
    border-color 0.3s ease,
    transform 0.3s ease,
    box-shadow 0.3s ease;
}
.project-card:hover {
  border-color: rgba(20, 184, 166, 0.3);
  transform: translateY(-4px);
  box-shadow:
    0 16px 40px rgba(0, 0, 0, 0.3),
    0 0 0 1px rgba(20, 184, 166, 0.1);
}
.project-card__img {
  position: relative;
  background: rgba(0, 0, 0, 0.25);
  overflow: hidden;
}
.project-card__img img {
  width: 100%;
  height: auto;
  display: block;
  object-fit: contain;
  transition: transform 0.5s ease;
}
.project-card:hover .project-card__img img {
  transform: scale(1.03);
}
.project-card__img-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    transparent 50%,
    rgba(15, 23, 42, 0.85) 100%
  );
  pointer-events: none;
}
.project-card__body {
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
.project-card__meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
}
.project-card__date {
  font-size: 11px;
  color: #475569;
}
.project-card__role {
  font-size: 11px;
  font-weight: 600;
  color: #14b8a6;
  background: rgba(20, 184, 166, 0.1);
  border: 1px solid rgba(20, 184, 166, 0.2);
  padding: 2px 8px;
  border-radius: 100px;
}
.project-card__title {
  font-size: 1.2rem;
  font-weight: 700;
  color: #f1f5f9;
}
.project-card__desc {
  font-size: 0.875rem;
  line-height: 1.6;
  color: #94a3b8;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.hp-field {
  position: absolute;
  left: -9999px;
  width: 1px;
  height: 1px;
  opacity: 0;
}
.project-card__techs {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.tech-badge {
  font-size: 11px;
  font-weight: 500;
  color: #94a3b8;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.08);
  padding: 3px 8px;
  border-radius: 6px;
}
.tech-badge--more {
  color: #14b8a6;
  border-color: rgba(20, 184, 166, 0.2);
  background: rgba(20, 184, 166, 0.05);
}
.project-card__actions {
  display: flex;
  gap: 8px;
  margin-top: 4px;
}

/* Boutons partagés */
.p-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 14px;
  border-radius: 8px;
  font-size: 12px;
  font-weight: 600;
  transition: all 0.2s ease;
  cursor: pointer;
  flex: 1;
}
.p-btn--primary {
  background: linear-gradient(135deg, #14b8a6, #0d9488);
  color: #fff;
  box-shadow: 0 2px 12px rgba(20, 184, 166, 0.25);
}
.p-btn--primary:hover:not(:disabled) {
  box-shadow: 0 4px 20px rgba(20, 184, 166, 0.4);
  transform: translateY(-1px);
}
.p-btn--primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
.p-btn--ghost {
  background: rgba(255, 255, 255, 0.04);
  color: #94a3b8;
  border: 1px solid rgba(255, 255, 255, 0.08);
  flex: 0 0 auto;
}
.p-btn--ghost:hover {
  background: rgba(255, 255, 255, 0.08);
  color: #f1f5f9;
  border-color: rgba(255, 255, 255, 0.15);
}
.p-btn--warn {
  background: rgba(249, 115, 22, 0.1);
  color: #fb923c;
  border: 1px solid rgba(249, 115, 22, 0.2);
  pointer-events: none;
}
.p-btn--muted {
  background: rgba(239, 68, 68, 0.1);
  color: #f87171;
  border: 1px solid rgba(239, 68, 68, 0.2);
  pointer-events: none;
}
.w-full {
  width: 100%;
}
.justify-center {
  justify-content: center;
}

/* Modal */
.cii-card {
  display: flex;
  align-items: flex-start;
  gap: 14px;
  padding: 1rem 1.25rem;
  margin-bottom: 1.5rem;
  text-align: left;
  border: 1px solid rgba(20, 184, 166, 0.25);
  border-radius: 14px;
  background: rgba(20, 184, 166, 0.06);
}
.cii-card__icon {
  flex-shrink: 0;
  margin-top: 2px;
  font-size: 20px;
  color: #14b8a6;
}
.cii-card__title {
  font-size: 14px;
  font-weight: 700;
  color: #f1f5f9;
}
.cii-card__text {
  margin-top: 4px;
  font-size: 13px;
  line-height: 1.6;
  color: #94a3b8;
}

.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.75);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 50;
  padding: 1rem;
}
.modal-box {
  position: relative;
  background: #111827;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 20px;
  max-width: 600px;
  width: 100%;
  max-height: 90vh;
  overflow-y: auto;
  padding: 2rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
.modal-close {
  position: absolute;
  top: 1rem;
  right: 1rem;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.05);
  color: #64748b;
  font-size: 13px;
  transition: all 0.2s;
}
.modal-close:hover {
  background: rgba(255, 255, 255, 0.1);
  color: #f1f5f9;
}
.modal-role {
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.1em;
  color: #14b8a6;
  text-transform: uppercase;
}
.modal-title {
  font-size: 1.75rem;
  font-weight: 800;
  color: #f1f5f9;
}
.modal-date {
  font-size: 12px;
  color: #475569;
}
.modal-desc {
  color: #94a3b8;
  line-height: 1.7;
  font-size: 14px;
}
.modal-more {
  list-style: none;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.modal-more li {
  font-size: 13px;
  color: #94a3b8;
  display: flex;
  align-items: flex-start;
}
.modal-techs {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.25s ease;
}
.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}
.modal-enter-active .modal-box,
.modal-leave-active .modal-box {
  transition: transform 0.25s ease;
}
.modal-enter-from .modal-box,
.modal-leave-to .modal-box {
  transform: scale(0.95) translateY(10px);
}

/* ===================== SKILLS ===================== */
.stats-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 2rem;
  margin-bottom: 4rem;
  flex-wrap: wrap;
}
.stat {
  text-align: center;
}
.stat__value {
  display: block;
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 800;
  background: linear-gradient(135deg, #5eead4, #14b8a6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1;
}
.stat__label {
  display: block;
  font-size: 12px;
  color: #475569;
  margin-top: 4px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}
.stat-sep {
  width: 1px;
  height: 40px;
  background: rgba(255, 255, 255, 0.07);
}
.skills-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  align-items: center;
}
@media (max-width: 768px) {
  .skills-grid {
    grid-template-columns: 1fr;
  }
  .tagcloud-wrap {
    display: flex;
    justify-content: center;
    overflow: hidden;
  }
}
.skills-desc {
  color: #94a3b8;
  line-height: 1.8;
  font-size: 1rem;
}
.tagcloud-wrap {
  display: flex;
  justify-content: center;
}

/* ===================== RESUME ===================== */
.resume-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
  max-width: 700px;
  margin: 0 auto;
}
.resume-card {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  padding: 1.75rem;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.07);
  border-radius: 16px;
  text-decoration: none;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}
.resume-card::before {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(20, 184, 166, 0.06), transparent);
  opacity: 0;
  transition: opacity 0.3s ease;
}
.resume-card:hover {
  border-color: rgba(20, 184, 166, 0.35);
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.25);
}
.resume-card:hover::before {
  opacity: 1;
}
.resume-card__icon {
  width: 52px;
  height: 52px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(20, 184, 166, 0.1);
  border: 1px solid rgba(20, 184, 166, 0.2);
  border-radius: 12px;
  font-size: 1.3rem;
  color: #14b8a6;
  flex-shrink: 0;
  transition: all 0.3s ease;
}
.resume-card:hover .resume-card__icon {
  background: rgba(20, 184, 166, 0.2);
  box-shadow: 0 0 20px rgba(20, 184, 166, 0.2);
}
.resume-card__title {
  font-size: 1rem;
  font-weight: 700;
  color: #f1f5f9;
}
.resume-card__sub {
  font-size: 12px;
  color: #475569;
  margin-top: 2px;
}
.resume-card__arrow {
  margin-left: auto;
  color: #334155;
  font-size: 13px;
  transition: all 0.3s ease;
}
.resume-card:hover .resume-card__arrow {
  color: #14b8a6;
  transform: translate(2px, -2px);
}

/* ===================== CONTACT ===================== */
.contact-wrap {
  max-width: 640px;
  margin: 0 auto;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 20px;
  padding: 2.5rem;
}
.contact-desc {
  text-align: center;
  color: #64748b;
  font-size: 14px;
  line-height: 1.7;
  margin-bottom: 2rem;
}
.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.contact-form__row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}
@media (max-width: 540px) {
  .contact-form__row {
    grid-template-columns: 1fr;
  }
  .contact-wrap {
    padding: 1.5rem;
  }
}
.form-field input,
.form-field textarea {
  width: 100%;
  padding: 12px 16px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 10px;
  color: #e2e8f0;
  font-size: 14px;
  font-family: inherit;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease;
  outline: none;
  resize: none;
}
.form-field input::placeholder,
.form-field textarea::placeholder {
  color: #334155;
}
.form-field input:focus,
.form-field textarea:focus {
  border-color: rgba(20, 184, 166, 0.5);
  box-shadow: 0 0 0 3px rgba(20, 184, 166, 0.08);
}

/* Notification */
.notif {
  position: fixed;
  bottom: 1.5rem;
  right: 1.5rem;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 20px;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 500;
  z-index: 100;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
}
.notif--success {
  background: rgba(16, 185, 129, 0.15);
  border: 1px solid rgba(16, 185, 129, 0.3);
  color: #34d399;
}
.notif--error {
  background: rgba(239, 68, 68, 0.15);
  border: 1px solid rgba(239, 68, 68, 0.3);
  color: #f87171;
}
.notif-enter-active,
.notif-leave-active {
  transition: all 0.3s ease;
}
.notif-enter-from,
.notif-leave-to {
  opacity: 0;
  transform: translateY(10px) scale(0.97);
}

/* ===================== TIMELINE ===================== */
.timeline {
  position: relative;
  max-width: 860px;
  margin: 0 auto;
}

.timeline::before {
  content: "";
  position: absolute;
  left: 50%;
  top: 0;
  bottom: 0;
  width: 1px;
  background: linear-gradient(
    to bottom,
    transparent,
    rgba(20, 184, 166, 0.25) 8%,
    rgba(20, 184, 166, 0.25) 92%,
    transparent
  );
  transform: translateX(-50%);
}

.tl-item {
  position: relative;
  width: calc(50% - 2.5rem);
  margin-bottom: 2.5rem;
}

.tl-left {
  margin-right: auto;
  padding-right: 0;
}

.tl-right {
  margin-left: auto;
  padding-left: 0;
}

.tl-dot {
  position: absolute;
  width: 11px;
  height: 11px;
  background: #0f172a;
  border: 2px solid rgba(20, 184, 166, 0.4);
  border-radius: 50%;
  top: 1.4rem;
  z-index: 2;
}

.tl-left .tl-dot {
  right: -2.95rem;
}

.tl-right .tl-dot {
  left: -2.95rem;
}

.tl-dot--active {
  border-color: #14b8a6;
  background: #14b8a6;
  box-shadow: 0 0 0 4px rgba(20, 184, 166, 0.12);
  animation: tlPulse 2.5s ease-in-out infinite;
}

@keyframes tlPulse {
  0%,
  100% {
    box-shadow: 0 0 0 4px rgba(20, 184, 166, 0.12);
  }
  50% {
    box-shadow: 0 0 0 8px rgba(20, 184, 166, 0.04);
  }
}

.tl-card {
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.07);
  border-radius: 16px;
  padding: 1.4rem;
  transition:
    border-color 0.3s ease,
    transform 0.3s ease,
    box-shadow 0.3s ease;
}

.tl-card:hover {
  border-color: rgba(20, 184, 166, 0.25);
  transform: translateY(-3px);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.2);
}

.tl-card__top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 0.75rem;
  margin-bottom: 0.5rem;
  flex-wrap: wrap;
}

.tl-name-wrap {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.tl-company {
  font-size: 1.05rem;
  font-weight: 700;
  color: #f1f5f9;
}

.tl-link-icon {
  font-size: 9px;
  color: #334155;
  transition: color 0.2s ease;
  margin-left: 2px;
}

.tl-card:hover .tl-link-icon {
  color: #14b8a6;
}

.tl-badge {
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 2px 8px;
  border-radius: 100px;
}

.tl-badge--current {
  color: #10b981;
  background: rgba(16, 185, 129, 0.1);
  border: 1px solid rgba(16, 185, 129, 0.25);
}

.tl-badge--type {
  color: #64748b;
  background: rgba(100, 116, 139, 0.08);
  border: 1px solid rgba(100, 116, 139, 0.15);
}

.tl-period {
  font-size: 11px;
  color: #475569;
  white-space: nowrap;
  padding-top: 3px;
}

.tl-role {
  font-size: 12px;
  font-weight: 600;
  color: #14b8a6;
  margin-bottom: 0.6rem;
}

.tl-desc {
  font-size: 13px;
  color: #64748b;
  line-height: 1.7;
  margin-bottom: 1rem;
}

.tl-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

@media (max-width: 768px) {
  .timeline::before {
    left: 14px;
  }

  .tl-item {
    width: 100%;
    padding-left: 2.5rem;
  }

  .tl-left,
  .tl-right {
    margin-left: 0;
    margin-right: 0;
  }

  .tl-left .tl-dot,
  .tl-right .tl-dot {
    left: 9px;
    right: auto;
  }
}

/* ===================== AI CARD ===================== */
.ai-card {
  position: relative;
  margin-bottom: 4rem;
  border-radius: 20px;
  overflow: hidden;
  border: 1px solid rgba(52, 211, 153, 0.2);
  background: linear-gradient(
    135deg,
    rgba(6, 78, 59, 0.12) 0%,
    rgba(15, 23, 42, 0.6) 60%
  );
}
.ai-card__glow {
  position: absolute;
  inset: 0;
  background: radial-gradient(
    ellipse 60% 60% at 20% 50%,
    rgba(52, 211, 153, 0.08) 0%,
    transparent 70%
  );
  pointer-events: none;
}
.ai-card__content {
  position: relative;
  padding: 2rem 2.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.ai-card__header {
  display: flex;
  align-items: center;
  gap: 8px;
}
.ai-card__icon {
  color: #34d399;
  font-size: 14px;
  animation: starPulse 3s ease-in-out infinite;
}
@keyframes starPulse {
  0%,
  100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.6;
    transform: scale(1.3);
  }
}
.ai-card__label {
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: #34d399;
  opacity: 0.9;
}
.ai-card__title {
  font-size: clamp(1.3rem, 3vw, 1.8rem);
  font-weight: 800;
  background: linear-gradient(135deg, #ffffff 0%, #6ee7b7 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: -0.02em;
}
.ai-card__desc {
  color: #94a3b8;
  font-size: 14px;
  line-height: 1.75;
  max-width: 640px;
}
.ai-card__tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.ai-tag {
  font-size: 12px;
  font-weight: 600;
  font-family: "Courier New", monospace;
  padding: 5px 12px;
  border-radius: 8px;
  background: rgba(52, 211, 153, 0.08);
  border: 1px solid rgba(52, 211, 153, 0.25);
  color: #6ee7b7;
  letter-spacing: 0.03em;
  transition: all 0.2s ease;
}
.ai-tag:hover {
  background: rgba(52, 211, 153, 0.15);
  border-color: rgba(52, 211, 153, 0.45);
  color: #a7f3d0;
}
</style>
