<script setup lang="ts">
import {
  cvCertifications,
  cvExperience,
  cvSummary,
  education,
  languages,
  profile,
  skills,
  socials,
} from '~/data/site'
import { useProfileBio } from '~/composables/useProfileBio'

definePageMeta({ layout: false })

useSeoMeta({
  title: `CV — ${profile.name}`,
  robots: 'noindex, follow',
})

useHead({
  htmlAttrs: { class: 'cv-print-html' },
  titleTemplate: (title) => title ?? profile.name,
  link: [{ rel: 'canonical', href: 'https://arthmelikyan.github.io/cv' }],
})

const { years } = useProfileBio()
const summary = computed(() => cvSummary.replace('{years}', String(years.value)))

const linkedIn = socials.find((s) => s.id === 'linkedin')
const github = socials.find((s) => s.id === 'github')

const skillGroups = [
  { label: 'Backend', group: 'backend' as const },
  { label: 'Frontend', group: 'frontend' as const },
  { label: 'Data, cache & search', group: 'database' as const },
  { label: 'Cloud, DevOps & infra', group: 'devops' as const },
  { label: 'Architecture & practices', group: 'architecture' as const },
  { label: 'Testing', group: 'testing' as const },
  { label: 'Other', group: 'language' as const },
]

const groupedSkills = skillGroups
  .map((g) => ({
    label: g.label,
    items: skills.filter((s) => s.group === g.group),
  }))
  .filter((g) => g.items.length > 0)
</script>

<template>
  <main class="page">
    <header class="cv-header">
      <h1 class="name">{{ profile.name }}</h1>
      <p class="role">{{ profile.role }}</p>
      <p class="availability">{{ profile.availability }}</p>
      <div class="accent-rule" aria-hidden="true" />
      <p class="contact">
        <a :href="`mailto:${profile.email}`">{{ profile.email }}</a>
        <span class="sep">{{ ' | ' }}</span>
        <a
          v-for="phone in profile.phones"
          :key="phone"
          :href="`tel:${phone.replace(/\s|-/g, '')}`"
          >{{ phone }}</a
        >
        <span class="sep">{{ ' | ' }}</span>
        <span class="nowrap">{{ profile.location }}</span>
        <span class="sep">{{ ' | ' }}</span>
        <a :href="linkedIn?.href" target="_blank" rel="noopener">{{
          linkedIn?.display
        }}</a>
        <span class="sep">{{ ' | ' }}</span>
        <a :href="github?.href" target="_blank" rel="noopener">{{
          github?.display
        }}</a>
        <span class="sep">{{ ' | ' }}</span>
        <a href="https://arthmelikyan.github.io" target="_blank" rel="noopener">
          arthmelikyan.github.io
        </a>
      </p>
    </header>

    <section class="section">
      <h2>Professional Summary</h2>
      <p class="lede">{{ summary }}</p>
    </section>

    <section class="section">
      <h2>Professional Experience</h2>
      <article
        v-for="job in cvExperience"
        :key="job.company + job.period"
        class="job"
      >
        <header class="job-header">
          <h3 class="company-line">
            {{ job.company }}
          </h3>
          <p class="job-role">{{ job.role }}</p>
          <p class="job-period">{{ job.period }} | {{ job.location }}</p>
        </header>
        <p v-if="job.context" class="job-context">{{ job.context }}</p>
        <ul class="bullets">
          <li v-for="ach in job.achievements" :key="ach">{{ ach }}</li>
        </ul>
        <p class="tech">
          <span class="tech-label">Technologies:</span>
          {{ job.technologies }}
        </p>
      </article>
    </section>

    <section class="section keep-together">
      <h2>Technical Skills</h2>
      <p v-for="g in groupedSkills" :key="g.label" class="line">
        <span class="line-label">{{ g.label }}:</span>
        {{ g.items.map((s) => s.title).join(', ') }}
      </p>
    </section>

    <section class="section keep-together">
      <h2>Education</h2>
      <p v-for="edu in education" :key="edu.period" class="line">
        <span class="line-label">{{ edu.name }}</span
        >, {{ edu.period }}
        <span v-if="edu.details" class="education-details">{{ edu.details }}</span>
      </p>
    </section>

    <section class="section keep-together">
      <h2>Certifications</h2>
      <p v-for="cert in cvCertifications" :key="cert.name" class="line">
        <span class="line-label">{{ cert.name }}</span
        >, {{ cert.issuer }}, {{ cert.year }}
      </p>
    </section>

    <section class="section keep-together">
      <h2>Languages</h2>
      <p class="line">
        {{ languages.map((l) => `${l.name} (${l.level})`).join(', ') }}
      </p>
    </section>
  </main>
</template>

<style>
.cv-print-html,
.cv-print-html body,
.cv-print-html #__nuxt {
  color-scheme: light;
  background: #ffffff !important;
  color: #14161c !important;
}

@page {
  size: A4;
  margin: 9.5mm 14mm;
}
</style>

<style scoped>
.page {
  font-family: Arial, Helvetica, sans-serif;
  color: #14161c;
  background: #ffffff;
  width: 210mm;
  margin: 0 auto;
  padding: 9.5mm 14mm;
  font-size: 9.2pt;
  line-height: 1.34;
  -webkit-font-smoothing: antialiased;
  font-kerning: none;
  font-variant-ligatures: none;
  box-sizing: border-box;
}

/* ---------- Header ---------- */
.cv-header {
  margin: 0 0 6pt;
}
.name {
  margin: 0 0 2pt;
  font-size: 22pt;
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1.05;
  color: #14161c;
}
.role {
  margin: 0 0 2pt;
  font-size: 11pt;
  font-weight: 400;
  color: #4a4f5a;
}
.availability {
  margin: 0 0 6pt;
  font-size: 9pt;
  font-weight: 600;
  color: #14161c;
}
.accent-rule {
  width: 44pt;
  height: 2.5pt;
  background: #fed136;
  border-radius: 2pt;
  margin: 0 0 6pt;
}
.contact {
  margin: 0;
  font-size: 9.5pt;
  color: #4a4f5a;
  line-height: 1.6;
}
.contact a,
.contact .nowrap {
  color: #14161c;
  text-decoration: none;
  white-space: nowrap;
}
.contact .sep {
  margin: 0 1pt;
  color: #8c919c;
}

/* ---------- Sections ---------- */
.section {
  margin-top: 4.5pt;
}
.section h2 {
  margin: 0 0 4.5pt;
  padding: 0 0 2pt;
  font-size: 9pt;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: normal;
  color: #14161c;
  border-bottom: 1.2pt solid #fed136;
  break-after: avoid-page;
}

.lede {
  margin: 0 0 4pt;
  color: #1a1d24;
}
.lede + .lede {
  margin-top: 3pt;
}

.bullets {
  margin: 3pt 0 0;
  padding-left: 13pt;
  list-style: disc;
}
.bullets li {
  margin: 1.5pt 0;
  color: #1a1d24;
  break-inside: avoid-page;
}

/* ---------- Job blocks ---------- */
.job {
  margin-top: 6.5pt;
  break-inside: avoid-page;
}
.job:first-of-type {
  margin-top: 0;
}
.job-header {
  margin: 0 0 2.5pt;
  break-after: avoid-page;
}
.company-line {
  margin: 0;
  font-size: 10.5pt;
  font-weight: 700;
}
.job-role {
  margin: 1pt 0;
  font-size: 9.3pt;
  font-weight: 500;
  color: #4a4f5a;
}
.job-context {
  margin: 0 0 2.5pt;
  padding-left: 6pt;
  border-left: 1.5pt solid #fed136;
  font-style: italic;
  color: #4a4f5a;
}
.job-period {
  margin: 1pt 0 0;
  font-size: 8.8pt;
  font-weight: 600;
  color: #4a4f5a;
  text-align: left;
}

/* ---------- Technologies line ---------- */
.tech {
  margin: 3pt 0 0;
  font-size: 8.8pt;
  color: #4a4f5a;
  line-height: 1.38;
}
.tech-label {
  font-weight: 700;
  color: #14161c;
}

/* ---------- Skills / education / certifications / languages ---------- */
.line {
  margin: 0 0 1.8pt;
  color: #1a1d24;
  line-height: 1.38;
}
.line:last-child {
  margin-bottom: 0;
}
.education-details {
  display: block;
  font-size: 9.5pt;
}
.line-label {
  font-weight: 700;
  color: #14161c;
}

.keep-together {
  break-inside: avoid-page;
}

/* ---------- Print ---------- */
@media print {
  .page {
    width: auto;
    margin: 0;
    padding: 0;
  }
  .no-print {
    display: none !important;
  }
  a {
    color: inherit;
    text-decoration: none;
  }
}
</style>
