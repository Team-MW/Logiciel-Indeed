<script setup lang="ts">
import { ref, computed } from 'vue'
import { 
  Download, 
  Upload, 
  Users, 
  FileSpreadsheet, 
  Search, 
  Plus,
  Info,
  ExternalLink,
  ClipboardCopy
} from 'lucide-vue-next'
import * as XLSX from 'xlsx'

interface Candidate {
  id: string
  name: string
  email: string
  phone: string
  jobTitle: string
  appliedDate: string
  status: string
  cvLink: string
  location: string
}

const candidates = ref<Candidate[]>([
  {
    id: '1',
    name: 'Jean Dupont',
    email: 'j.dupont@email.fr',
    phone: '06 12 34 56 78',
    jobTitle: 'Développeur Fullstack',
    appliedDate: '2026-04-10',
    status: 'Nouveau',
    cvLink: 'https://indeed.com/cv/123',
    location: 'Paris, FR'
  },
  {
    id: '2',
    name: 'Sarah Martin',
    email: 's.martin@example.com',
    phone: '07 89 45 61 23',
    jobTitle: 'Chef de Projet',
    appliedDate: '2026-04-12',
    status: 'En cours',
    cvLink: 'https://indeed.com/cv/456',
    location: 'Lyon, FR'
  }
])

const searchQuery = ref('')
const isImporting = ref(false)
const importData = ref('')

const filteredCandidates = computed(() => {
  return candidates.value.filter(c => 
    c.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
    c.jobTitle.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
})

const exportToExcel = () => {
  const data = candidates.value.map(c => ({
    'Nom': c.name,
    'Email': c.email,
    'Téléphone': c.phone,
    'Poste': c.jobTitle,
    'Date de candidature': c.appliedDate,
    'Localisation': c.location,
    'Lien CV': c.cvLink,
    'Statut': c.status
  }))

  const worksheet = XLSX.utils.json_to_sheet(data)
  const workbook = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(workbook, worksheet, 'Candidatures Indeed')
  
  // Custom column widths
  const wscols = [
    { wch: 25 }, // Nom
    { wch: 30 }, // Email
    { wch: 15 }, // Tel
    { wch: 25 }, // Poste
    { wch: 15 }, // Date
    { wch: 20 }, // Location
    { wch: 40 }, // CV
    { wch: 15 }  // Statut
  ]
  worksheet['!cols'] = wscols

  XLSX.writeFile(workbook, `Export_Candidats_Indeed_${new Date().toISOString().split('T')[0]}.xlsx`)
}

const handleImport = () => {
  try {
    const data = JSON.parse(importData.value)
    if (Array.isArray(data)) {
      candidates.value = [...data, ...candidates.value]
      isImporting.value = false
      importData.value = ''
      alert('Importation réussie !')
    }
  } catch (e) {
    alert('Format invalide. Veuillez coller le JSON généré par l\'extracteur.')
  }
}

const copyExtractorScript = () => {
  const script = `
(async () => {
  const extract = () => {
    const cards = document.querySelectorAll('.jobsearch-CandidateCard');
    return Array.from(cards).map((card, i) => {
      const name = card.querySelector('[data-testid="candidate-card-name"]')?.innerText || 'Inconnu';
      const job = card.querySelector('[data-testid="candidate-card-job-title"]')?.innerText || '';
      const date = card.querySelector('[data-testid="candidate-card-applied-date"]')?.innerText || '';
      const email = card.querySelector('[data-testid="candidate-card-email"]')?.innerText || '';
      const phone = card.querySelector('[data-testid="candidate-card-phone"]')?.innerText || '';
      const location = card.querySelector('[data-testid="candidate-card-location"]')?.innerText || '';
      const cvLink = card.querySelector('a[href*="/cv/"]')?.href || window.location.href;
      
      return {
        id: Date.now() + i + '',
        name,
        email,
        phone,
        jobTitle: job,
        appliedDate: date,
        status: 'Importé',
        cvLink,
        location
      };
    });
  };
  
  const data = extract();
  console.log(JSON.stringify(data, null, 2));
  alert('Extraction réussie ! ' + data.length + ' candidats trouvés. Les données sont dans la console (F12) et copiées dans le presse-papiers.');
  copy(JSON.stringify(data));
})();`.trim()
  
  navigator.clipboard.writeText(script)
  alert('Script copié ! Collez-le dans la console F12 sur votre page Indeed Employer.')
}
</script>

<template>
  <div class="app-container">
    <aside class="sidebar glass">
      <div class="logo">
        <span class="logo-icon">M</span>
        <span class="logo-text">MetaDX <span class="sub">Recrutement</span></span>
      </div>

      <nav>
        <a href="#" class="nav-item active">
          <Users :size="20" />
          Candidats
        </a>
        <a href="#" class="nav-item">
          <FileSpreadsheet :size="20" />
          Rapports
        </a>
      </nav>

      <div class="bottom-card glass">
        <Info :size="18" />
        <p>Utilisez l'extracteur pour importer vos données Indeed.</p>
        <button @click="copyExtractorScript" class="btn btn-outline btn-sm">
          <ClipboardCopy :size="14" />
          Copier Script
        </button>
      </div>
    </aside>

    <main class="content">
      <header class="top-bar">
        <h1 class="gradient-text">Tableau de bord</h1>
        
        <div class="actions">
          <button @click="isImporting = true" class="btn btn-outline">
            <Upload :size="18" />
            Importer
          </button>
          <button @click="exportToExcel" class="btn btn-primary">
            <Download :size="18" />
            Exporter Excel
          </button>
        </div>
      </header>

      <div class="stats-grid">
        <div class="stat-card glass">
          <span class="stat-label">Total Candidats</span>
          <span class="stat-value">{{ candidates.length }}</span>
        </div>
        <div class="stat-card glass">
          <span class="stat-label">Nouveaux ce mois</span>
          <span class="stat-value">12</span>
        </div>
        <div class="stat-card glass">
          <span class="stat-label">Postes Ouverts</span>
          <span class="stat-value">4</span>
        </div>
      </div>

      <div class="table-section glass">
        <div class="table-header">
          <h2>Liste des candidats</h2>
          <div class="search-box">
            <Search :size="18" />
            <input v-model="searchQuery" type="text" placeholder="Rechercher un candidat..." />
          </div>
        </div>

        <table class="candidate-table">
          <thead>
            <tr>
              <th>Candidat</th>
              <th>Poste / Localisation</th>
              <th>Date App.</th>
              <th>Contact</th>
              <th>CV</th>
              <th>Statut</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="candidate in filteredCandidates" :key="candidate.id">
              <td>
                <div class="cand-info">
                  <div class="avatar">{{ candidate.name.charAt(0) }}</div>
                  <div>
                    <div class="name">{{ candidate.name }}</div>
                    <div class="sub">{{ candidate.email }}</div>
                  </div>
                </div>
              </td>
              <td>
                <div class="job">{{ candidate.jobTitle }}</div>
                <div class="loc">{{ candidate.location }}</div>
              </td>
              <td>{{ candidate.appliedDate }}</td>
              <td>{{ candidate.phone }}</td>
              <td>
                <a :href="candidate.cvLink" target="_blank" class="cv-link">
                  <ExternalLink :size="16" />
                  Voir CV
                </a>
              </td>
              <td>
                <span class="status-badge" :class="candidate.status.toLowerCase()">
                  {{ candidate.status }}
                </span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </main>

    <!-- Modal Import -->
    <div v-if="isImporting" class="modal-overlay" @click.self="isImporting = false">
      <div class="modal glass">
        <h3>Importer depuis Indeed</h3>
        <p>Collez ici le JSON généré par le script extracteur :</p>
        <textarea v-model="importData" placeholder="[{...}]"></textarea>
        <div class="modal-actions">
          <button @click="isImporting = false" class="btn btn-outline">Annuler</button>
          <button @click="handleImport" class="btn btn-primary">Confirmer l'Importation</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.app-container {
  display: flex;
  min-height: 100vh;
  width: 100%;
  padding: 1rem;
  gap: 1rem;
  box-sizing: border-box;
}

.sidebar {
  width: 280px;
  display: flex;
  flex-direction: column;
  padding: 1.5rem;
  flex-shrink: 0;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 3rem;
}

.logo-icon {
  background: var(--primary);
  color: white;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  font-weight: bold;
}

.logo-text {
  font-size: 1.25rem;
  font-weight: 700;
  display: flex;
  flex-direction: column;
}

.logo-text .sub {
  font-size: 0.7rem;
  font-weight: 400;
  color: var(--text-muted);
  margin-top: -2px;
}

nav {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  flex-grow: 1;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 1rem;
  text-decoration: none;
  color: var(--text-muted);
  border-radius: 10px;
  transition: all 0.2s;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.05);
  color: var(--text);
}

.nav-item.active {
  background: var(--primary);
  color: white;
}

.bottom-card {
  padding: 1.25rem;
  font-size: 0.85rem;
  color: var(--text-muted);
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.btn-sm {
  padding: 0.5rem 1rem;
  font-size: 0.8rem;
}

.content {
  flex-grow: 1;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.actions {
  display: flex;
  gap: 0.75rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.stat-card {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.stat-label {
  color: var(--text-muted);
  font-size: 0.9rem;
}

.stat-value {
  font-size: 2rem;
  font-weight: 700;
}

.table-section {
  padding: 1.5rem;
}

.table-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.search-box {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  background: var(--surface);
  border: 1px solid var(--border);
  padding: 0.5rem 1rem;
  border-radius: 10px;
  width: 300px;
}

.search-box input {
  background: transparent;
  border: none;
  color: white;
  width: 100%;
  outline: none;
}

.candidate-table {
  width: 100%;
  border-collapse: collapse;
}

.candidate-table th {
  text-align: left;
  padding: 1rem;
  color: var(--text-muted);
  font-weight: 500;
  border-bottom: 1px solid var(--border);
}

.candidate-table td {
  padding: 1rem;
  border-bottom: 1px solid var(--border);
}

.cand-info {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.avatar {
  width: 40px;
  height: 40px;
  background: var(--border);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

.name {
  font-weight: 600;
}

.cv-link {
  color: var(--primary);
  text-decoration: none;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.9rem;
}

.status-badge {
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
}

.status-badge.nouveau { background: rgba(99, 102, 241, 0.2); color: #818cf8; }
.status-badge.en_cours { background: rgba(245, 158, 11, 0.2); color: #fbbf24; }
.status-badge.importé { background: rgba(16, 185, 129, 0.2); color: #34d399; }

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0,0,0,0.7);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
}

.modal {
  width: 500px;
  padding: 2rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.modal textarea {
  width: 100%;
  height: 200px;
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 1rem;
  color: white;
  font-family: monospace;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
}
</style>
