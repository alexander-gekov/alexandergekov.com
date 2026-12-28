<template>
  <ClientOnly>
    <div class="relative w-full overflow-hidden font-sans">
      <PageBorder />
      <NavBar class="relative z-50 max-w-2xl mx-auto pointer-events-auto" />

      <ProfileHeader class="z-50" />

      <div class="relative max-w-2xl mx-auto border-0 px-4 lg:px-0 pointer-events-none">
        <div class="mt-10 mb-16 space-y-20 pointer-events-auto">
          <ExperienceSection :experiences="experiences" />
          <DeveloperRelationsSection :items="developerRelations" />
          <ContributionsSection :contributions="contributions" />
        </div>
      </div>

      <ProjectsSection :projects="projects" />

      <div class="relative z-10 max-w-2xl mx-auto border-0 pb-32 px-4 lg:px-0 mt-16 space-y-20">
        <BlogPostsSection :blog-posts="blogPosts" />
        <ConferenceTalksSection :talks="conferenceTalks" />
        <CodeSnippetsSection :snippets="codeSnippets" />
      </div>
    </div>
  </ClientOnly>
</template>

<script setup lang="ts">
const projects = [
  {
    name: "Snow Duty",
    description:
      "A snow cleaning simulator inspired by the real debate in Sofia that clearing the sidewalk is the residents' duty.",
    image: "/snow-duty.jpg",
    demo: "https://snow-duty.pages.dev/",
  },
  {
    name: "Bookwrap Studio",
    description:
      "Turn a front cover into a print-ready full book wrap.",
    image: "/bookwrap-studio.png",
    github: "https://github.com/alexander-gekov/bookwrap-studio",
    demo: "https://bookwrap-studio.vercel.app/",
  },
  {
    name: "Infinite Alchemy",
    description:
      "AI-powered Little Alchemy Clone.",
    image: "/infinitealchemy.png",
    github: "https://github.com/alexander-gekov/infinite-alchemy",
    demo: "https://infinitealchemy.alexandergekov.com/",
  },
  {
    name: "PriceBarometer",
    description:
      "A platform to track prices of products from supermarkets.",
    image: "/price-barometer.png",
    demo: "https://prices.alexandergekov.com/",
  },
  {
    name: "Better Pinterest",
    description:
      "A Chrome extension that turns any Pinterest grid into a fullscreen slide view.",
    image: "/better-pinterest.png",
    github: "https://github.com/alexander-gekov/better-pinterest",
    demo: "https://better-pinterest.alexandergekov.com/",
  },
  {
    name: "Pawns",
    description:
      "An open-source puzzle game.",
    image: "/pawns.png",
    demo: "https://pawns.vercel.app/",
  },
  {
    name: "washere",
    description:
      "A skill for couples. Surprise your loved one when they have a win in their agent.",
    image: "/washere.png",
    github: "https://github.com/alexander-gekov/washere",
    demo: "https://washere.alexandergekov.com/",
  },
  {
    name: "Horo",
    description:
      "An open-source puzzle game.",
    image: "/taengo.png",
    demo: "https://horo-game.vercel.app/",
  },
  {
    name: "Stitch",
    description:
      "An open-source connect the dots puzzle game.",
    image: "/ziip.png",
    demo: "https://stitch-connect.vercel.app/",
  },
  {
    name: "upstash-search-ui-vue",
    description:
      "Port of @upstash/search-ui for Vue.",
    image: "/upstash.png",
    github: "https://github.com/alexander-gekov/upstash-search-ui-vue",
    npm: "https://www.npmjs.com/package/upstash-search-ui-vue",
    demo: "https://upstash-search-ui-vue-demo.vercel.app/",
  },
  {
    name: "a12v-stack",
    description:
      "Modern Nuxt 3 App Boilerplate",
    image: "/a12v.png",
    github: "https://github.com/alexander-gekov/a12v-stack",
    npm: "https://www.npmjs.com/package/create-a12v-app",
    demo: "https://a12v-stack.vercel.app/",
  },
  {
    name: "GitHubGarden",
    description:
      "Interactive visualization of your GitHub contributions",
    image: "/githubgarden.png",
    github: "https://github.com/alexander-gekov/github-garden",
    demo: "https://github-garden.vercel.app/",
  },
  {
    name: "Wedding Website",
    description:
      "My own wedding website built with React, Next.js and Framer Motion",
    image: "/wedding-website.png",
    demo: "https://alexandellie.vercel.app/en/",
  },
];

const experiences = [
  {
    company: "n8n",
    title: "Product Engineer",
    date: "Mar 2026 - Present",
    image: "/n8n-icon.svg",
    description: "On the Relay team, contributing to n8n Connect — n8n's AI and Services Gateway.",
  },
  {
    company: "TalentSight Inc.",
    title: "Co-Founder & CTO",
    date: "Nov 2023 - Present",
    image: "/talsight.png",
    description: "Building a platform to help companies find and hire the best talent through AI-powered matching and intelligent candidate screening.",
  },
  {
    company: "OfficeRnD",
    title: "Frontend Developer",
    date: "Sep 2023 - Nov 2023",
    image: "/officernd.png",
    description: "Developing modern web applications for workspace management solutions using React, Redux and TypeScript.",
  },
  {
    company: "Axion Biosystems (formerly Cytosmart)",
    title: "Software Engineer",
    date: "Nov 2020 - July 2023",
    image: "/axion.png",
    description: "Building software solutions for cell analysis and imaging systems, developing UIs for scientific instruments and data visualization tools using Vue.js and TypeScript and WebGL.",
  },
];

const developerRelations = [
  {
    title: "Cursor Ambassador",
    description: "Organising meetups and helping in Discord",
    date: "November 2025 - Present",
  },
  {
    title: "Supabase Ambassador",
    description: "Organising Supabase Meetups in Sofia",
    date: "Jan 2025 - Present",
  },
  {
    title: "Storyblok Ambassador",
    description: "Creating YouTube videos, blog posts and helping in Discord",
    date: "Apr 2023 - Apr 2024",
  },
];

const conferenceTalks = [
  {
    title: "Prefetch Strategies to Boost the Performance of Your Vue.JS App",
    href: "https://gitnation.com/contents/prefetch-strategies-to-boost-the-performance-of-your-vuejs-app",
    event: "Vue.js London 2023",
  },
  {
    title: "AI in Vue using Vercel AI SDK + Cloudflare Workers",
    href: "https://vimeo.com/reviews/b402bdb9-1636-472e-b101-0f65f3d9b765/videos/1086311030",
    event: "Vue.js Global Summit 2025 AI Day",
  },
  {
    title: "TanStack Query: Is this the best paradigm for Data Fetching?",
    href: "https://vimeo.com/reviews/b402bdb9-1636-472e-b101-0f65f3d9b765/videos/1086311030",
    event: "Vue.js Global Summit 2025 Vue Day",
  },
];

const [{ data: blogPosts }, { data: contributions }] = await Promise.all([
  useFetch<Array<{ title: string; href: string; date: string }>>('/api/blog-posts'),
  useFetch('/api/github-contributions'),
])

const codeSnippets = [
  {
    title: 'Text Roll Effect',
    href: 'https://codesandbox.io/s/3y2mmg',
    platform: 'CodeSandbox',
  },
  {
    title: 'Mask Cursor Effect',
    href: 'https://codesandbox.io/s/8z8p2q',
    platform: 'CodeSandbox',
  },
]
</script>
