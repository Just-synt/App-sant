<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Santé Éduc — Étape 2 : Modules d'Apprentissage</title>
  <!-- Tailwind CSS pour un design moderne et responsive -->
  <script src="https://tailwindcss.com"></script>
  <!-- SDK Supabase JS v2 -->
  <script src="https://jsdelivr.net"></script>
</head>
<body class="bg-slate-50 text-slate-800 font-sans min-h-screen flex flex-col">

  <!-- Barre de navigation -->
  <header class="bg-emerald-700 text-white shadow-md">
    <div class="max-w-5xl mx-auto px-4 py-4 flex justify-between items-center">
      <div class="flex items-center space-x-2">
        <span class="text-2xl">🩺</span>
        <h1 class="text-xl font-bold tracking-tight">Santé Éduc <span class="text-xs bg-emerald-900 px-2 py-1 rounded ml-2">Version A • Étape 2</span></h1>
      </div>
      <div class="flex items-center space-x-4">
        <span id="user-email" class="text-sm text-emerald-100 hidden sm:inline">Chargement...</span>
        <button id="btn-logout" class="bg-emerald-800 hover:bg-emerald-900 text-sm px-3 py-1.5 rounded transition">
          Déconnexion
        </button>
      </div>
    </div>
  </header>

  <!-- Contenu Principal -->
  <main class="flex-grow max-w-5xl mx-auto w-full px-4 py-8">
    
    <!-- En-tête et Barre de progression -->
    <div class="bg-white rounded-xl shadow-sm border border-slate-200 p-6 mb-8">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-4">
        <div>
          <h2 class="text-2xl font-bold text-slate-900">Votre parcours d'éducation santé</h2>
          <p class="text-slate-500 text-sm mt-1">Consultez les fiches pratiques et validez vos acquis étape par étape.</p>
        </div>
        <div class="text-right">
          <span id="progress-text" class="text-lg font-bold text-emerald-700">0% complété</span>
        </div>
      </div>
      <div class="w-full bg-slate-200 rounded-full h-3 overflow-hidden">
        <div id="progress-bar" class="bg-emerald-600 h-3 rounded-full transition-all duration-500" style="width: 0%"></div>
      </div>
    </div>

    <!-- Zone de notification / erreur -->
    <div id="alert-box" class="hidden mb-6 p-4 rounded-lg text-sm font-medium"></div>

    <!-- Grille des modules -->
    <div id="modules-container" class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <!-- Squelette de chargement -->
      <div class="animate-pulse bg-white p-6 rounded-xl border border-slate-200 h-48"></div>
      <div class="animate-pulse bg-white p-6 rounded-xl border border-slate-200 h-48"></div>
    </div>

  </main>

  <!-- Modale de lecture d'un module -->
  <div id="module-modal" class="fixed inset-0 bg-slate-900/60 hidden items-center justify-center p-4 z-50">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] flex flex-col shadow-2xl overflow-hidden">
      <div class="p-6 border-b border-slate-100 flex justify-between items-start">
        <div>
          <span id="modal-category" class="text-xs font-semibold uppercase tracking-wider text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-full">Catégorie</span>
          <h3 id="modal-title" class="text-xl font-bold text-slate-900 mt-2">Titre du module</h3>
        </div>
        <button id="btn-close-modal" class="text-slate-400 hover:text-slate-600 text-2xl leading-none">&times;</button>
      </div>
      <div id="modal-content" class="p-6 overflow-y-auto text-slate-700 leading-relaxed space-y-4">
        <!-- Contenu injecté ici -->
      </div>
      <div class="p-4 bg-slate-50 border-t border-slate-100 flex justify-end space-x-3">
        <button id="btn-close-modal-bottom" class="px-4 py-2 text-sm font-medium text-slate-600 hover:text-slate-800">Fermer</button>
        <button id="btn-complete-module" class="px-5 py-2 text-sm font-medium bg-emerald-600 hover:bg-emerald-700 text-white rounded-lg shadow-sm transition">
          ✓ Marquer comme terminé
        </button>
      </div>
    </div>
  </div>

  <!-- Script Supabase & Logique Métier -->
  <script>
    // 1. CONFIGURATION SUPABASE (À REMPLACER)
    const SUPABASE_URL = 'https://VOTRE_PROJET.supabase.co';
    const SUPABASE_ANON_KEY = 'VOTRE_CLE_ANON_PUBLIQUE';
    const supabaseClient = supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

    // État global
    let currentUser = null;
    let modulesList = [];
    let completedModuleIds = new Set();
    let activeModuleId = null;

    // Éléments DOM
    const userEmailEl = document.getElementById('user-email');
    const modulesContainer = document.getElementById('modules-container');
    const progressBar = document.getElementById('progress-bar');
    const progressText = document.getElementById('progress-text');
    const alertBox = document.getElementById('alert-box');
    const modal = document.getElementById('module-modal');

    // Initialisation au chargement
    document.addEventListener('DOMContentLoaded', async () => {
      await checkAuth();
      if (currentUser) {
        await loadData();
      }
    });

    // 2. VÉRIFICATION DE LA SESSION UTILISATEUR
    async function checkAuth() {
      const { data: { session }, error } = await supabaseClient.auth.getSession();
      
      if (error || !session) {
        // Redirection vers l'étape 1 (connexion) si non connecté
        showAlert("Session expirée ou non connectée. Redirection...", "bg-amber-100 text-amber-800");
        // Décommentez la ligne ci-dessous quand etape1.html est prêt :
        // window.location.href = 'etape1.html';
        return;
      }

      currentUser = session.user;
      userEmailEl.textContent = currentUser.email;
      userEmailEl.classList.remove('hidden');
    }

    // 3. CHARGEMENT DES MODULES ET DE LA PROGRESSION
    async function loadData() {
      try {
        // Récupérer tous les modules
        const { data: modules, error: modError } = await supabaseClient
          .from('modules_sante')
          .select('*')
          .order('created_at', { ascending: true });

        if (modError) throw modError;
        modulesList = modules || [];

        // Récupérer la progression de l'utilisateur
        const { data: progress, error: progError } = await supabaseClient
          .from('progression_utilisateur')
          .select('module_id')
          .eq('user_id', currentUser.id)
          .eq('complete', true);

        if (progError) throw progError;
        completedModuleIds = new Set(progress.map(p => p.module_id));

        renderModules();
        updateProgress();

      } catch (err) {
        console.error(err);
        showAlert("Erreur lors du chargement des données : " + err.message, "bg-red-100 text-red-800");
      }
    }

    // 4. AFFICHAGE DES CARTES MODULES
    function renderModules() {
      if (modulesList.length === 0) {
        modulesContainer.innerHTML = `<p class="text-slate-500 col-span-2 text-center py-8">Aucun module disponible pour le moment.</p>`;
        return;
      }

      modulesContainer.innerHTML = modulesList.map(mod => {
        const isDone = completedModuleIds.has(mod.id);
        return `
          <div class="bg-white rounded-xl border ${isDone ? 'border-emerald-300 bg-emerald-50/20' : 'border-slate-200'} p-6 shadow-sm hover:shadow-md transition flex flex-col justify-between">
            <div>
              <div class="flex justify-between items-center mb-3">
                <span class="text-xs font-semibold uppercase tracking-wider text-emerald-700 bg-emerald-100 px-2.5 py-1 rounded-full">
                  ${mod.categorie}
                </span>
                <span class="text-xs text-slate-400">⏱ ${mod.duree_minutes} min</span>
              </div>
              <h3 class="text-lg font-bold text-slate-900 mb-2">${mod.titre}</h3>
              <p class="text-sm text-slate-600 line-clamp-3 mb-4">${mod.description || ''}</p>
            </div>
            
            <div class="pt-4 border-t border-slate-100 flex items-center justify-between">
              ${isDone 
                ? `<span class="text-xs font-bold text-emerald-600 flex items-center">✅ Terminé</span>` 
                : `<span class="text-xs text-slate-400">À découvrir</span>`
              }
              <button onclick="openModule('${mod.id}')" class="text-sm font-semibold text-emerald-700 hover:text-emerald-900">
                Lire le module →
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    // 5. GESTION DE LA MODALE & VALIDATION
    window.openModule = function(id) {
      const mod = modulesList.find(m => m.id === id);
      if (!mod) return;

      activeModuleId = id;
      document.getElementById('modal-category').textContent = mod.categorie;
      document.getElementById('modal-title').textContent = mod.titre;
      document.getElementById('modal-content').innerHTML = `<p>${(mod.contenu || mod.description).replace(/\n/g, '<br>')}</p>`;

      const btnComplete = document.getElementById('btn-complete-module');
      if (completedModuleIds.has(id)) {
        btnComplete.textContent = "✓ Déjà validé";
        btnComplete.disabled = true;
        btnComplete.classList.add('opacity-50', 'cursor-not-allowed');
      } else {
        btnComplete.textContent = "✓ Marquer comme terminé";
        btnComplete.disabled = false;
        btnComplete.classList.remove('opacity-50', 'cursor-not-allowed');
      }

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    };

    function closeModal() {
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      activeModuleId = null;
    }

    document.getElementById('btn-close-modal').addEventListener('click', closeModal);
    document.getElementById('btn-close-modal-bottom').addEventListener('click', closeModal);
document.getElementById('btn-complete-module').addEventListener('click', async () => {
if (!activeModuleId || !currentUser) return;
const btn = document.getElementById('btn-complete-module');
btn.textContent = "Enregistrement...";
btn.disabled = true;
const { error } = await supabaseClient
.from('progression_utilisateur')
.upsert({
user_id: currentUser.id,
module_id: activeModuleId,
complete: true
}, { onConflict: 'user_id,module_id' });
if (error) {
showAlert("Impossible de sauvegarder la progression : " + error.message, "bg-red-100 text-red-800");
btn.disabled = false;
btn.textContent = "✓ Marquer comme terminé";
return;
}
completedModuleIds.add(activeModuleId);
renderModules();
updateProgress();
closeModal();
showAlert("Félicitations ! Votre progression a été enregistrée.", "bg-emerald-100 text-emerald-800");
});
// Mise à jour de la barre de progression
function updateProgress() {
const total = modulesList.length;
const done = completedModuleIds.size;
const percent = total === 0 ? 0 : Math.round((done / total) * 100);
progressBar.style.width = ${percent}%;
progressText.textContent = ${percent}% complété (${done}/${total});
}
// Déconnexion
document.getElementById('btn-logout').addEventListener('click', async () => {
await supabaseClient.auth.signOut();
window.location.href = 'etape1.html';
});
function showAlert(msg, classes) {
alertBox.textContent = msg;
alertBox.className = mb-6 p-4 rounded-lg text-sm font-medium ${classes};
alertBox.classList.remove('hidden');
setTimeout(() => alertBox.classList.add('hidden'), 5000);
}
    
<FollowUp>
Pour adapter ce code à votre architecture exacte, pourriez-vous me préciser :
* Les **noms exacts de vos tables et colonnes** dans Supabase (si vous les avez déjà créées)
* Le contenu de **l'Étape 1** (inscription/connexion simple ou formulaire de profil santé)
* Si vous souhaitez ajouter un **quiz d'évaluation** avant de valider un module

Je pourrai ainsi ajuster les requêtes SQL et JavaScript sur mesure.
</FollowUp>
    // Enregistrer la progression dans Supabase

