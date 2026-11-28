<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'

const API_BASE = 'https://api.4y44nkh4l3d.dev'
const profiles = ref([])
const selectedProfile = ref(null)
const searchInput = ref('')
const searchQuery = ref('')
const loading = ref(false)
const loadingMore = ref(false)
const error = ref('')
const total = ref(0)
const offset = ref(0)
const pageSize = 50

const isDetail = computed(() => selectedProfile.value !== null)
const hasMore = computed(() => profiles.value.length < total.value)

function apiUrl(path) {
  return new URL(path, API_BASE).toString()
}

function avatarFallback(profile) {
  const name = profile.display_name || profile.username || 'G'
  return name.trim().charAt(0).toUpperCase() || 'G'
}

async function loadProfiles({ reset = false } = {}) {
  if (loading.value || loadingMore.value) return
  if (reset) {
    loading.value = true
    profiles.value = []
    total.value = 0
    offset.value = 0
  } else {
    loadingMore.value = true
  }
  error.value = ''

  try {
    const params = new URLSearchParams({
      limit: String(pageSize),
      offset: String(reset ? 0 : offset.value),
    })
    if (searchQuery.value) params.set('q', searchQuery.value)
    const response = await fetch(apiUrl(`/api/v1/profiles?${params}`))
    if (!response.ok) throw new Error(`The profile API returned HTTP ${response.status}.`)
    const result = await response.json()
    profiles.value = reset ? result.data : [...profiles.value, ...result.data]
    total.value = result.pagination.total
    offset.value = profiles.value.length
  } catch (cause) {
    error.value = cause instanceof Error ? cause.message : 'Profiles could not be loaded.'
  } finally {
    loading.value = false
    loadingMore.value = false
  }
}

async function searchProfiles() {
  searchQuery.value = searchInput.value.trim()
  await loadProfiles({ reset: true })
}

async function openProfile(profileId) {
  loading.value = true
  error.value = ''
  selectedProfile.value = null
  try {
    const response = await fetch(apiUrl(`/api/v1/profiles/${encodeURIComponent(profileId)}`))
    if (response.status === 404) throw new Error('This profile is no longer published or could not be found.')
    if (!response.ok) throw new Error(`The profile API returned HTTP ${response.status}.`)
    selectedProfile.value = await response.json()
    window.history.pushState({}, '', `${import.meta.env.BASE_URL}profiles/?id=${encodeURIComponent(profileId)}`)
  } catch (cause) {
    error.value = cause instanceof Error ? cause.message : 'This profile could not be loaded.'
  } finally {
    loading.value = false
  }
}

function closeProfile({ updateHistory = true } = {}) {
  selectedProfile.value = null
  error.value = ''
  if (updateHistory) {
    window.history.pushState({}, '', `${import.meta.env.BASE_URL}profiles/`)
  }
}

function handleHistoryChange() {
  const profileId = new URLSearchParams(window.location.search).get('id')
  if (profileId) {
    openProfileFromUrl(profileId)
  } else {
    closeProfile({ updateHistory: false })
    loadProfiles({ reset: true })
  }
}

async function openProfileFromUrl(profileId) {
  loading.value = true
  error.value = ''
  try {
    const response = await fetch(apiUrl(`/api/v1/profiles/${encodeURIComponent(profileId)}`))
    if (response.status === 404) throw new Error('This profile is no longer published or could not be found.')
    if (!response.ok) throw new Error(`The profile API returned HTTP ${response.status}.`)
    selectedProfile.value = await response.json()
  } catch (cause) {
    error.value = cause instanceof Error ? cause.message : 'This profile could not be loaded.'
  } finally {
    loading.value = false
  }
}

function imageUrl(path) {
  return path ? apiUrl(path) : ''
}

function githubUrl(value) {
  const github = String(value || '').trim()
  if (/^https:\/\/github\.com\//i.test(github)) return github
  return `https://github.com/${encodeURIComponent(github.replace(/^@/, ''))}`
}

onMounted(() => {
  window.addEventListener('popstate', handleHistoryChange)
  const profileId = new URLSearchParams(window.location.search).get('id')
  if (profileId) openProfileFromUrl(profileId)
  else loadProfiles({ reset: true })
})

onUnmounted(() => window.removeEventListener('popstate', handleHistoryChange))
</script>

<template>
  <section class="profile-browser">
    <header v-if="!isDetail" class="browser-heading">
      <div>
        <p class="eyebrow">GLOBALHOST COMMUNITY</p>
        <h2>Developer profiles</h2>
        <p class="intro">Discover the people building, learning and sharing in GlobalHost.</p>
      </div>
      <span v-if="!loading && !error" class="profile-count">{{ total }} published profiles</span>
    </header>

    <template v-if="!isDetail">
      <form class="search-bar" @submit.prevent="searchProfiles">
        <label class="sr-only" for="profile-search">Search profiles</label>
        <input
          id="profile-search"
          v-model="searchInput"
          type="search"
          placeholder="Search names, usernames, languages, skills or projects"
        >
        <button type="submit" :disabled="loading">Search</button>
      </form>

      <p v-if="error" class="notice error" role="alert">{{ error }}</p>
      <div v-else-if="loading && profiles.length === 0" class="notice">Loading published profiles…</div>
      <div v-else-if="profiles.length === 0" class="empty-state">
        <h3>No profiles found</h3>
        <p>Try a different name, language, skill or project.</p>
      </div>

      <div v-else class="profile-list">
        <button
          v-for="profile in profiles"
          :key="profile.id"
          class="profile-row"
          type="button"
          @click="openProfile(profile.id)"
        >
          <span class="avatar-wrap">
            <img
              v-if="profile.avatar_url"
              class="avatar"
              :src="profile.avatar_url"
              :alt="`${profile.display_name || profile.username || 'Member'}'s avatar`"
              loading="lazy"
            >
            <span v-else class="avatar avatar-fallback">{{ avatarFallback(profile) }}</span>
          </span>
          <span class="profile-summary">
            <span class="profile-name">{{ profile.display_name || profile.username || 'GlobalHost member' }}</span>
            <span v-if="profile.username" class="profile-username">@{{ profile.username }}</span>
            <span v-if="profile.custom_status" class="profile-status">{{ profile.custom_status }}</span>
            <span v-if="profile.about" class="profile-about">{{ profile.about }}</span>
            <span v-if="profile.languages || profile.skills" class="profile-tags">
              <span v-if="profile.languages">{{ profile.languages }}</span>
              <span v-if="profile.skills">{{ profile.skills }}</span>
            </span>
          </span>
          <span class="row-arrow" aria-hidden="true">›</span>
        </button>
      </div>

      <button
        v-if="hasMore"
        class="load-more"
        type="button"
        :disabled="loadingMore"
        @click="loadProfiles()"
      >
        {{ loadingMore ? 'Loading…' : 'Load more profiles' }}
      </button>
    </template>

    <template v-else>
      <button class="back-button" type="button" @click="closeProfile()">← All profiles</button>
      <p v-if="error" class="notice error" role="alert">{{ error }}</p>
      <div v-else-if="loading" class="notice">Loading profile…</div>
      <article v-else-if="selectedProfile" class="discord-profile">
        <div
          v-if="selectedProfile.images?.banner"
          class="profile-banner"
          :style="{ backgroundImage: `url(${imageUrl(selectedProfile.images.banner)})` }"
        />
        <div class="profile-identity">
          <img
            v-if="selectedProfile.avatar_url"
            class="detail-avatar"
            :src="selectedProfile.avatar_url"
            :alt="`${selectedProfile.display_name || selectedProfile.username || 'Member'}'s avatar`"
          >
          <span v-else class="detail-avatar avatar-fallback">{{ avatarFallback(selectedProfile) }}</span>
          <div class="identity-copy">
            <div class="identity-title">
              <h2>{{ selectedProfile.display_name || selectedProfile.username || 'GlobalHost member' }}</h2>
              <img
                v-if="selectedProfile.images?.badge"
                class="profile-badge"
                :src="imageUrl(selectedProfile.images.badge)"
                alt="Custom profile badge"
              >
            </div>
            <p v-if="selectedProfile.username" class="detail-username">@{{ selectedProfile.username }}</p>
            <p v-if="selectedProfile.custom_status" class="detail-status">{{ selectedProfile.custom_status }}</p>
          </div>
          <a
            v-if="selectedProfile.github"
            class="github-link"
            :href="githubUrl(selectedProfile.github)"
            target="_blank"
            rel="noopener noreferrer"
          >GitHub ↗</a>
        </div>

        <div class="profile-content">
          <section v-if="selectedProfile.about" class="profile-section">
            <h3>About me</h3><p>{{ selectedProfile.about }}</p>
          </section>
          <section v-if="selectedProfile.languages" class="profile-section">
            <h3>Programming languages</h3><p>{{ selectedProfile.languages }}</p>
          </section>
          <section v-if="selectedProfile.skills" class="profile-section">
            <h3>Skills and tools</h3><p>{{ selectedProfile.skills }}</p>
          </section>
          <section v-if="selectedProfile.learning_goals" class="profile-section">
            <h3>Currently learning</h3><p>{{ selectedProfile.learning_goals }}</p>
          </section>
          <section v-if="selectedProfile.achievements" class="profile-section">
            <h3>Achievements</h3><p>{{ selectedProfile.achievements }}</p>
          </section>
          <section v-if="selectedProfile.interests" class="profile-section">
            <h3>Interests</h3><p>{{ selectedProfile.interests }}</p>
          </section>
          <section v-if="selectedProfile.devices" class="profile-section">
            <h3>Devices</h3><p>{{ selectedProfile.devices }}</p>
          </section>
          <section v-if="selectedProfile.favourite_brands" class="profile-section">
            <h3>Favourite brands</h3><p>{{ selectedProfile.favourite_brands }}</p>
          </section>
          <section v-if="selectedProfile.favourite_games" class="profile-section">
            <h3>Favourite games</h3><p>{{ selectedProfile.favourite_games }}</p>
          </section>
          <section v-if="selectedProfile.featured_project" class="profile-section featured">
            <h3>Featured project</h3><p>{{ selectedProfile.featured_project }}</p>
          </section>
          <section v-if="selectedProfile.projects?.length" class="profile-section">
            <h3>Projects</h3>
            <div class="project-list">
              <div v-for="project in selectedProfile.projects" :key="project.id" class="project-item">
                <h4>{{ project.name }}</h4>
                <p v-if="project.description">{{ project.description }}</p>
                <p v-if="project.technologies" class="project-tech">{{ project.technologies }}</p>
                <div class="project-links">
                  <a v-if="project.repository_url" :href="project.repository_url" target="_blank" rel="noopener noreferrer">Repository ↗</a>
                  <a v-if="project.demo_url" :href="project.demo_url" target="_blank" rel="noopener noreferrer">Live demo ↗</a>
                </div>
              </div>
            </div>
          </section>
          <section v-if="selectedProfile.links?.length" class="profile-section">
            <h3>Links</h3>
            <ul class="external-links">
              <li v-for="link in selectedProfile.links" :key="link.id">
                <a :href="link.url" target="_blank" rel="noopener noreferrer">{{ link.label }} ↗</a>
              </li>
            </ul>
          </section>
          <p
            v-if="!selectedProfile.about && !selectedProfile.languages && !selectedProfile.skills && !selectedProfile.learning_goals && !selectedProfile.achievements && !selectedProfile.interests && !selectedProfile.devices && !selectedProfile.favourite_brands && !selectedProfile.favourite_games && !selectedProfile.featured_project && !selectedProfile.projects?.length && !selectedProfile.links?.length"
            class="empty-profile"
          >This member has not added any additional profile details yet.</p>
        </div>
      </article>
    </template>
  </section>
</template>

<style scoped>
.profile-browser { color: var(--vp-c-text-1); }
.browser-heading { display:flex; align-items:flex-end; justify-content:space-between; gap:20px; margin:0 0 24px; }
.browser-heading h2 { margin:0; font-size:2rem; letter-spacing:-.035em; }
.eyebrow { margin:0 0 8px; color:#8b91a7; font-size:.72rem; font-weight:700; letter-spacing:.12em; }
.intro { margin:8px 0 0; color:var(--vp-c-text-2); }
.profile-count { color:var(--vp-c-text-2); font-size:.85rem; white-space:nowrap; }
.search-bar { display:flex; gap:10px; margin:24px 0; }
.search-bar input { flex:1; min-width:0; border:1px solid #42434a; border-radius:7px; padding:12px 14px; background:#232428; color:#f2f3f5; font:inherit; }
.search-bar button,.load-more { border:0; border-radius:7px; padding:0 20px; background:#5865f2; color:white; font:inherit; font-weight:600; cursor:pointer; }
.search-bar button:disabled,.load-more:disabled { opacity:.6; cursor:wait; }
.profile-list { display:flex; flex-direction:column; gap:10px; }
.profile-row { display:flex; align-items:center; gap:16px; width:100%; padding:16px; border:1px solid #3b3d45; border-radius:9px; background:#2b2d31; color:inherit; text-align:left; cursor:pointer; transition:border-color .15s,background .15s; }
.profile-row:hover { border-color:#5865f2; background:#30333a; }
.avatar-wrap { flex:0 0 52px; }
.avatar { display:block; width:52px; height:52px; border-radius:50%; object-fit:cover; background:#202127; }
.avatar-fallback { display:grid; place-items:center; color:white; background:#5865f2; font-size:1.25rem; font-weight:700; }
.profile-summary { display:flex; flex:1; min-width:0; flex-direction:column; gap:3px; }
.profile-name { color:#f2f3f5; font-weight:700; }
.profile-username { color:#b5bac1; font-size:.85rem; }
.profile-status,.profile-about { overflow:hidden; color:#dbdee1; font-size:.9rem; text-overflow:ellipsis; white-space:nowrap; }
.profile-tags { display:flex; flex-wrap:wrap; gap:6px; margin-top:5px; }
.profile-tags span { max-width:100%; overflow:hidden; border-radius:4px; padding:3px 7px; background:#202127; color:#b5bac1; font-size:.75rem; text-overflow:ellipsis; white-space:nowrap; }
.row-arrow { color:#b5bac1; font-size:1.6rem; }
.load-more { display:block; min-height:42px; margin:20px auto 0; }
.notice,.empty-state { margin:24px 0; border:1px solid #3b3d45; border-radius:8px; padding:18px; background:#2b2d31; color:#b5bac1; }
.notice.error { border-color:#a9444b; color:#f2b8bd; }
.empty-state h3 { margin:0 0 6px; color:#f2f3f5; }
.empty-state p { margin:0; }
.back-button { margin:0 0 18px; border:0; padding:8px 0; background:transparent; color:#aeb7ff; font:inherit; cursor:pointer; }
.discord-profile { overflow:hidden; border:1px solid #3b3d45; border-radius:10px; background:#313338; }
.profile-banner { height:180px; background-color:#232428; background-position:center; background-size:cover; }
.profile-identity { display:flex; align-items:center; gap:16px; padding:22px 24px; background:#2b2d31; }
.detail-avatar { flex:0 0 76px; width:76px; height:76px; border:5px solid #2b2d31; border-radius:50%; object-fit:cover; background:#202127; }
.identity-copy { flex:1; min-width:0; }
.identity-title { display:flex; align-items:center; gap:9px; }
.identity-copy h2 { margin:0; color:#f2f3f5; font-size:1.45rem; }
.profile-badge { width:25px; height:25px; border-radius:5px; object-fit:cover; }
.detail-username { margin:2px 0 0; color:#b5bac1; }
.detail-status { margin:8px 0 0; color:#dbdee1; }
.github-link { border:1px solid #4a4d55; border-radius:6px; padding:8px 11px; color:#f2f3f5; font-size:.85rem; text-decoration:none; white-space:nowrap; }
.profile-content { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:0 28px; padding:8px 24px 24px; }
.profile-section { min-width:0; padding:17px 0; border-bottom:1px solid #41434a; }
.profile-section h3 { margin:0 0 8px; color:#b5bac1; font-size:.75rem; font-weight:700; letter-spacing:.06em; text-transform:uppercase; }
.profile-section p { margin:0; color:#f2f3f5; white-space:pre-line; overflow-wrap:anywhere; }
.profile-section.featured { border-left:3px solid #5865f2; padding-left:12px; }
.project-list { display:flex; flex-direction:column; gap:12px; }
.project-item { border-radius:7px; padding:13px; background:#232428; }
.project-item h4 { margin:0 0 6px; color:#f2f3f5; font-size:1rem; }
.project-item p { color:#dbdee1; font-size:.9rem; }
.project-item .project-tech { margin-top:8px; color:#b5bac1; font-size:.8rem; }
.project-links { display:flex; flex-wrap:wrap; gap:14px; margin-top:10px; }
.profile-browser a { color:#aeb7ff; }
.external-links { margin:0; padding-left:18px; }
.external-links li+li { margin-top:5px; }
.empty-profile { grid-column:1/-1; padding:18px 0; color:#b5bac1; }
.sr-only { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip:rect(0,0,0,0); white-space:nowrap; border:0; }
@media (max-width:650px) {
  .browser-heading { align-items:flex-start; flex-direction:column; gap:6px; }
  .search-bar { flex-direction:column; }
  .search-bar button { min-height:42px; }
  .profile-row { align-items:flex-start; gap:12px; padding:13px; }
  .avatar-wrap,.avatar { width:44px; height:44px; flex-basis:44px; }
  .profile-content { grid-template-columns:1fr; padding:4px 17px 18px; }
  .profile-identity { flex-wrap:wrap; padding:17px; }
  .detail-avatar { width:64px; height:64px; flex-basis:64px; }
  .github-link { margin-left:80px; }
  .profile-banner { height:130px; }
}
</style>
