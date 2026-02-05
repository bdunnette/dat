<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount, watch } from "vue";
import PouchDB from "pouchdb";

// Solve the constructor/ESM mismatch
const db = new ((PouchDB as any).default || PouchDB)("derby_attendance");

// Data structures
interface SkaterHistoryItem {
  date: string;
  derbyName: string;
  number: string;
}

interface Coach {
  id: number;
  name: string;
  derbyName: string;
  number: string;
  role: string;
}

interface Skater {
  id: number;
  derbyName: string;
  number: string;
  joinDate: string;
  guardianName: string;
  guardianPhone: string;
  active?: boolean;
  history?: SkaterHistoryItem[];
}

interface Session {
  id: number;
  date: string;
  skaterAttendance: Record<number, boolean>;
  coachAttendance: Record<number, boolean>;
  notes: string;
}

// State
const skaters = ref<Skater[]>([
  {
    id: 1,
    derbyName: "Thunder Thighs",
    number: "42",
    joinDate: "2024-01-15",
    guardianName: "Mary Johnson",
    guardianPhone: "555-0101",
  },
  {
    id: 2,
    derbyName: "Crash Queen",
    number: "88",
    joinDate: "2024-02-01",
    guardianName: "Jose Martinez",
    guardianPhone: "555-0102",
  },
  {
    id: 3,
    derbyName: "Roller Rebel",
    number: "13",
    joinDate: "2024-01-20",
    guardianName: "Sarah Davis",
    guardianPhone: "555-0103",
  },
  {
    id: 4,
    derbyName: "Speed Demon",
    number: "07",
    joinDate: "2024-03-10",
    guardianName: "Kevin White",
    guardianPhone: "555-0104",
  },
  {
    id: 5,
    derbyName: "Blockade Betty",
    number: "55",
    joinDate: "2024-03-15",
    guardianName: "Lisa Brown",
    guardianPhone: "555-0105",
  },
  {
    id: 6,
    derbyName: "Jammer Jive",
    number: "22",
    joinDate: "2024-04-01",
    guardianName: "Mike Wilson",
    guardianPhone: "555-0106",
  },
  {
    id: 7,
    derbyName: "Pivot Power",
    number: "99",
    joinDate: "2024-04-05",
    guardianName: "Rachel Green",
    guardianPhone: "555-0107",
  },
  {
    id: 8,
    derbyName: "Skatin Star",
    number: "11",
    joinDate: "2024-04-10",
    guardianName: "David Miller",
    guardianPhone: "555-0108",
  },
  {
    id: 9,
    derbyName: "Derby Dreamer",
    number: "01",
    joinDate: "2024-05-01",
    guardianName: "Anna Taylor",
    guardianPhone: "555-0109",
  },
  {
    id: 10,
    derbyName: "Bruise Brother",
    number: "66",
    joinDate: "2024-05-15",
    guardianName: "Chris Evans",
    guardianPhone: "555-0110",
  },
]);

const coaches = ref<Coach[]>([
  {
    id: 1,
    name: "Sarah Miller",
    derbyName: "Coach Carnage",
    number: "HC",
    role: "Head Coach",
  },
  {
    id: 2,
    name: "Mike Ross",
    derbyName: "Ref-er-ence",
    number: "B1",
    role: "Bench Coach",
  },
  {
    id: 3,
    name: "Jessica Pearson",
    derbyName: "Track Titan",
    number: "C3",
    role: "Assistant Coach",
  },
  {
    id: 4,
    name: "Harvey Specter",
    derbyName: "Whistle Wizard",
    number: "C4",
    role: "Technical Lead",
  },
]);

const sessions = ref<Session[]>([
  {
    id: 1,
    date: "2026-02-01",
    skaterAttendance: {
      1: true,
      2: true,
      3: false,
      4: true,
      5: true,
      6: false,
      7: true,
      8: true,
      9: false,
      10: true,
    },
    coachAttendance: { 1: true, 2: false, 3: true, 4: true },
    notes: "Blocking fundamentals and track awareness.",
  },
  {
    id: 2,
    date: "2026-02-03",
    skaterAttendance: {
      1: true,
      2: false,
      3: true,
      4: true,
      5: false,
      6: true,
      7: true,
      8: false,
      9: true,
      10: true,
    },
    coachAttendance: { 1: true, 2: true, 3: false, 4: true },
    notes: "Focus on jammer positioning and speed starts.",
  },
  {
    id: 3,
    date: "2026-02-05",
    skaterAttendance: {
      1: true,
      2: true,
      3: true,
      4: false,
      5: true,
      6: true,
      7: false,
      8: true,
      9: true,
      10: false,
    },
    coachAttendance: { 1: true, 2: true, 3: true, 4: true },
    notes: "Scrimmage practice - focus on communication.",
  },
]);

const activeView = ref<"dashboard" | "roster" | "attendance" | "settings">(
  "dashboard",
);
const showAddPersonModal = ref<"skater" | "coach" | null>(null);
const editingSkater = ref<Skater | null>(null);
const editingCoach = ref<Coach | null>(null);
const showNewSessionModal = ref(false);
const isCheckInMode = ref(false);
const couchDbUrl = ref("");
const syncStatus = ref<"disconnected" | "syncing" | "paused" | "error">(
  "disconnected",
);
const syncError = ref("");
let syncHandler: any = null;
let remoteDB: any = null;
const getToday = () => new Date().toISOString().slice(0, 10);

// Forms
const newSkater = ref<Omit<Skater, "id">>({
  derbyName: "",
  number: "",
  joinDate: getToday(),
  guardianName: "",
  guardianPhone: "",
  active: true,
});

const editSkaterForm = ref<Skater>({
  id: 0,
  derbyName: "",
  number: "",
  joinDate: getToday(),
  guardianName: "",
  guardianPhone: "",
  active: true,
});

const newCoach = ref<Omit<Coach, "id">>({
  name: "",
  derbyName: "",
  number: "",
  role: "Guest Coach",
});

const editCoachForm = ref<Coach>({
  id: 0,
  name: "",
  derbyName: "",
  number: "",
  role: "",
});

// Session state
const currentSkaterAttendance = ref<Record<number, boolean>>({});
const currentCoachAttendance = ref<Record<number, boolean>>({});
const sessionDate = ref(getToday());
const sessionNotes = ref("");

// Computed
const nextSkaterId = computed(
  () => Math.max(0, ...skaters.value.map((s) => s.id)) + 1,
);
const activeSkaters = computed(() =>
  skaters.value.filter((s) => s.active !== false),
);
const nextCoachId = computed(
  () => Math.max(0, ...coaches.value.map((c) => c.id)) + 1,
);
const nextSessionId = computed(
  () => Math.max(0, ...sessions.value.map((s) => s.id)) + 1,
);

const recentSessions = computed(() => {
  return [...sessions.value].sort(
    (a, b) => new Date(b.date).getTime() - new Date(a.date).getTime(),
  );
});

const latestSession = computed(() => recentSessions.value[0] || null);

// Persistence Logic
async function loadData() {
  try {
    const result = (await db.get("app_state")) as any;
    skaters.value = result.skaters || [];
    coaches.value = result.coaches || [];
    sessions.value = result.sessions || [];
    // Do not load couchDbUrl to avoid exposing stored credentials
  } catch (err: any) {
    if (err.status !== 404) console.error("Load failed:", err);
  }
}

function setupSync() {
  if (syncHandler) {
    syncHandler.cancel();
    syncHandler = null;
  }
  if (remoteDB) {
    remoteDB.close();
    remoteDB = null;
  }

  if (!couchDbUrl.value) {
    syncStatus.value = "disconnected";
    return;
  }

  try {
    remoteDB = new ((PouchDB as any).default || PouchDB)(couchDbUrl.value);
    syncStatus.value = "syncing";
    syncHandler = db
      .sync(remoteDB, {
        live: true,
        retry: true,
      })
      .on("change", (info: any) => {
        if (info.direction === "pull") {
          const docs = info.change && info.change.docs;
          if (
            Array.isArray(docs) &&
            docs.some((doc: any) => doc && doc._id === "app_state")
          ) {
            loadData();
          }
        }
      })
      .on("paused", () => {
        syncStatus.value = "paused";
      })
      .on("active", () => {
        syncStatus.value = "syncing";
      })
      .on("error", (err: any) => {
        syncStatus.value = "error";
        syncError.value = err.message || "Sync connection failed";
        console.error("Sync error:", err);
      })
      .on("denied", (err: any) => {
        syncStatus.value = "error";
        syncError.value = "Permission denied";
        console.error("Sync denied:", err);
      });
  } catch (err: any) {
    syncStatus.value = "error";
    syncError.value = err.message;
  }
}

async function persistData() {
  try {
    let doc: any;
    try {
      doc = await db.get("app_state");
    } catch (err: any) {
      if (err.status === 404) doc = { _id: "app_state" };
      else throw err;
    }
    doc.skaters = JSON.parse(JSON.stringify(skaters.value));
    doc.coaches = JSON.parse(JSON.stringify(coaches.value));
    doc.sessions = JSON.parse(JSON.stringify(sessions.value));
    // Intentionally do not persist couchDbUrl to avoid storing credentials in plaintext
    await db.put(doc);
  } catch (err) {
    console.error("Save failed:", err);
  }
}

onMounted(async () => {
  await loadData();
  if (couchDbUrl.value) {
    setupSync();
  }
});

onBeforeUnmount(() => {
  if (syncHandler) {
    syncHandler.cancel();
  }
  if (remoteDB) {
    remoteDB.close();
  }
});

watch(
  [skaters, coaches, sessions],
  () => {
    persistData();
  },
  { deep: true },
);

// Methods
function addSkater() {
  if (!newSkater.value.derbyName) return;
  skaters.value.push({ id: nextSkaterId.value, ...newSkater.value });
  newSkater.value = {
    derbyName: "",
    number: "",
    joinDate: getToday(),
    guardianName: "",
    guardianPhone: "",
    active: true,
  };
  showAddPersonModal.value = null;
}

function startEditSkater(skater: Skater) {
  editSkaterForm.value = { ...skater };
  editingSkater.value = skater;
}

function saveEditSkater() {
  const index = skaters.value.findIndex(
    (s) => s.id === editSkaterForm.value.id,
  );
  if (index !== -1) {
    const old = skaters.value[index];
    if (!old) return;

    const updated = { ...editSkaterForm.value };

    // Check for changes in name or number
    if (old.derbyName !== updated.derbyName || old.number !== updated.number) {
      if (!updated.history) updated.history = [];
      updated.history.push({
        date: getToday(),
        derbyName: old.derbyName,
        number: old.number,
      });
    }

    skaters.value[index] = updated;
  }
  editingSkater.value = null;
}

function addCoach() {
  if (!newCoach.value.name) return;
  coaches.value.push({ id: nextCoachId.value, ...newCoach.value });
  newCoach.value = { name: "", derbyName: "", number: "", role: "Guest Coach" };
  showAddPersonModal.value = null;
}

function startEditCoach(coach: Coach) {
  editCoachForm.value = { ...coach };
  editingCoach.value = coach;
}

function saveEditCoach() {
  const index = coaches.value.findIndex((c) => c.id === editCoachForm.value.id);
  if (index !== -1) {
    coaches.value[index] = { ...editCoachForm.value };
  }
  editingCoach.value = null;
}

function toggleSkaterCheckIn(skaterId: number) {
  if (!latestSession.value) return;
  const session = sessions.value.find((s) => s.id === latestSession.value?.id);
  if (session) {
    session.skaterAttendance[skaterId] = !session.skaterAttendance[skaterId];
  }
}

function removeSkater(id: number) {
  if (confirm("Remove skater?"))
    skaters.value = skaters.value.filter((s) => s.id !== id);
}

function removeCoach(id: number) {
  if (confirm("Remove coach?"))
    coaches.value = coaches.value.filter((c) => c.id !== id);
}

function startNewSession() {
  currentSkaterAttendance.value = {};
  activeSkaters.value.forEach(
    (s) => (currentSkaterAttendance.value[s.id] = false),
  );
  currentCoachAttendance.value = {};
  coaches.value.forEach((c) => (currentCoachAttendance.value[c.id] = false));
  sessionDate.value = getToday();
  sessionNotes.value = "";
  showNewSessionModal.value = true;
}

function saveSession() {
  sessions.value.push({
    id: nextSessionId.value,
    date: sessionDate.value,
    skaterAttendance: { ...currentSkaterAttendance.value },
    coachAttendance: { ...currentCoachAttendance.value },
    notes: sessionNotes.value,
  });
  showNewSessionModal.value = false;
}

function deleteSession(id: number) {
  if (confirm("Delete session?"))
    sessions.value = sessions.value.filter((s) => s.id !== id);
}

function formatDate(dateStr: string) {
  return new Date(dateStr).toLocaleDateString("en-US", {
    weekday: "short",
    month: "short",
    day: "numeric",
  });
}

// CSV Export
function downloadCSV(csvContent: string, fileName: string) {
  const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });
  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");
  link.href = url;
  link.setAttribute("download", fileName);
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
}

function exportSkatersToCSV() {
  const headers = [
    "Derby Name",
    "Number",
    "Join Date",
    "Guardian Name",
    "Guardian Phone",
    "Status",
  ];
  const data = skaters.value.map((s) => [
    `"${s.derbyName}"`,
    `"${s.number}"`,
    s.joinDate,
    `"${s.guardianName}"`,
    `"${s.guardianPhone}"`,
    s.active === false ? "Inactive" : "Active",
  ]);
  const csv = [headers.join(","), ...data.map((row) => row.join(","))].join(
    "\n",
  );
  downloadCSV(csv, `junior-derby-roster-${getToday()}.csv`);
}

function exportAttendanceToCSV() {
  const headers = ["Date", "Notes", "Skaters Present", "Coaches Present"];
  const data = sessions.value.map((s) => [
    s.date,
    `"${s.notes.replace(/"/g, '""')}"`,
    Object.values(s.skaterAttendance).filter(Boolean).length,
    Object.values(s.coachAttendance).filter(Boolean).length,
  ]);
  const csv = [headers.join(","), ...data.map((row) => row.join(","))].join(
    "\n",
  );
  downloadCSV(csv, `junior-derby-attendance-${getToday()}.csv`);
}
</script>

<template>
  <div id="app">
    <div class="container">
      <!-- Header -->
      <header class="header fade-in">
        <div class="header-content">
          <div class="logo-section">
            <div class="logo-icon">�</div>
            <div>
              <h1>SLOTH</h1>
              <p class="subtitle">Junior Derby Tracker</p>
            </div>
          </div>
        </div>
      </header>

      <!-- Navigation -->
      <nav v-if="!isCheckInMode" class="nav-tabs slide-in">
        <button
          :class="['nav-tab', { active: activeView === 'dashboard' }]"
          @click="activeView = 'dashboard'"
        >
          🏠 Public Dashboard
        </button>
        <button
          :class="['nav-tab', { active: activeView === 'attendance' }]"
          @click="activeView = 'attendance'"
        >
          📋 Attendance
        </button>
        <button
          :class="['nav-tab', { active: activeView === 'roster' }]"
          @click="activeView = 'roster'"
        >
          👥 Roster
        </button>
        <button
          :class="['nav-tab', { active: activeView === 'settings' }]"
          @click="activeView = 'settings'"
        >
          ⚙️ Settings
        </button>
      </nav>

      <div v-if="isCheckInMode" class="kiosk-banner fade-in">
        <div class="flex items-center gap-md">
          <span class="pulse-dot"></span>
          <strong>Self Check-in Mode Active</strong>
        </div>
        <button class="btn btn-ghost btn-sm" @click="isCheckInMode = false">
          Exit Mode
        </button>
      </div>

      <!-- Public Dashboard View -->
      <div v-if="activeView === 'dashboard'" class="view-container">
        <div class="dashboard-grid">
          <!-- Coach Status Section -->
          <div class="card public-section">
            <div class="flex justify-between items-start mb-lg">
              <div>
                <div class="section-badge">Live Status</div>
                <h2>🧑‍🏫 Current Coaches</h2>
              </div>
              <button
                v-if="!isCheckInMode"
                class="btn btn-ghost btn-xs"
                @click="isCheckInMode = true"
              >
                Enable Check-in
              </button>
            </div>
            <div v-if="latestSession" class="status-list">
              <template v-for="coach in coaches" :key="coach.id">
                <div
                  v-if="
                    isCheckInMode || latestSession.coachAttendance[coach.id]
                  "
                  class="attendance-item"
                  :class="{ absent: !latestSession.coachAttendance[coach.id] }"
                >
                  <div class="skater-info">
                    <div class="skater-number coach-number">
                      {{ coach.number }}
                    </div>
                    <div>
                      <div class="skater-derby-name">{{ coach.derbyName }}</div>
                      <div class="skater-real-name">{{ coach.role }}</div>
                    </div>
                  </div>
                  <span
                    v-if="isCheckInMode"
                    class="badge pointer"
                    :class="
                      latestSession.coachAttendance[coach.id]
                        ? 'badge-success'
                        : 'badge-danger'
                    "
                    @click="
                      latestSession.coachAttendance[coach.id] =
                        !latestSession.coachAttendance[coach.id]
                    "
                  >
                    {{
                      latestSession.coachAttendance[coach.id]
                        ? "Checked In"
                        : "Not Here"
                    }}
                  </span>
                  <span v-else class="badge badge-success">On Track</span>
                </div>
              </template>
              <div
                v-if="
                  !isCheckInMode &&
                  Object.values(latestSession.coachAttendance).filter(Boolean)
                    .length === 0
                "
                class="text-center p-xl color-tertiary"
              >
                No coaches currently present
              </div>
            </div>
            <div v-else class="text-center p-xl">No session data available</div>
          </div>

          <!-- Skater Attendance Section -->
          <div class="card public-section">
            <div class="section-badge">
              {{ isCheckInMode ? "Kiosk" : "Live Display" }}
            </div>
            <h2>
              🛼 {{ isCheckInMode ? "Skater Check-in" : "Skaters at Practice" }}
            </h2>
            <p class="mb-lg color-tertiary">
              Last session:
              {{ latestSession ? formatDate(latestSession.date) : "N/A" }}
            </p>

            <div v-if="latestSession" class="skater-attendance-grid">
              <template v-for="skater in activeSkaters" :key="skater.id">
                <div
                  v-if="
                    isCheckInMode || latestSession.skaterAttendance[skater.id]
                  "
                  class="skater-status-cell interactive"
                  :class="{
                    present: latestSession.skaterAttendance[skater.id],
                  }"
                  @click="isCheckInMode ? toggleSkaterCheckIn(skater.id) : null"
                  :title="isCheckInMode ? 'Click to toggle attendance' : ''"
                >
                  <div class="status-dot"></div>
                  <div class="cell-number">{{ skater.number }}</div>
                  <div class="cell-name">{{ skater.derbyName }}</div>
                </div>
              </template>
              <div
                v-if="
                  !isCheckInMode &&
                  Object.values(latestSession.skaterAttendance).filter(Boolean)
                    .length === 0
                "
                class="flex-col items-center justify-center p-xl color-tertiary"
                style="grid-column: 1 / -1"
              >
                <p>No skaters have checked in yet.</p>
              </div>
            </div>
          </div>
        </div>

        <!-- League Highlights -->
      </div>

      <!-- Attendance View -->
      <div v-if="activeView === 'attendance'" class="view-container">
        <div class="view-header">
          <h2>📋 Session Management</h2>
          <div class="flex gap-sm">
            <button class="btn btn-ghost" @click="exportAttendanceToCSV">
              📥 Export CSV
            </button>
            <button class="btn btn-primary" @click="startNewSession">
              ➕ Record New Practice
            </button>
          </div>
        </div>

        <div class="sessions-grid">
          <div
            v-for="session in recentSessions"
            :key="session.id"
            class="session-card card"
          >
            <div class="session-header">
              <div>
                <h3>{{ formatDate(session.date) }}</h3>
                <p class="session-meta">
                  Coach:
                  {{
                    Object.values(session.coachAttendance).filter(Boolean)
                      .length
                  }}/{{ coaches.length }} | Skaters:
                  {{
                    Object.values(session.skaterAttendance).filter(Boolean)
                      .length
                  }}/{{ skaters.length }}
                </p>
              </div>
              <button
                class="btn-icon btn-danger"
                @click="deleteSession(session.id)"
              >
                🗑️
              </button>
            </div>
            <div v-if="session.notes" class="session-notes">
              "{{ session.notes }}"
            </div>
          </div>
        </div>
      </div>

      <!-- Roster View -->
      <div v-if="activeView === 'roster'" class="view-container">
        <!-- Coaches Section -->
        <div class="view-header">
          <h2>🧑‍🏫 Coaches</h2>
          <button
            class="btn btn-secondary"
            @click="showAddPersonModal = 'coach'"
          >
            ➕ Add Coach
          </button>
        </div>
        <div class="roster-grid mb-2xl">
          <div
            v-for="coach in coaches"
            :key="coach.id"
            class="skater-card card"
          >
            <div class="skater-card-header">
              <div class="skater-number-badge coach-badge">
                {{ coach.number }}
              </div>
              <div class="flex gap-sm">
                <button
                  class="btn-icon"
                  @click="startEditCoach(coach)"
                  title="Edit coach"
                >
                  ✏️
                </button>
                <button
                  class="btn-icon btn-danger"
                  @click="removeCoach(coach.id)"
                  title="Remove coach"
                >
                  🗑️
                </button>
              </div>
            </div>
            <h3>{{ coach.derbyName }}</h3>
            <p>{{ coach.role }}</p>
          </div>
        </div>

        <!-- Skaters Section -->
        <div class="view-header">
          <h2>🛼 Skaters</h2>
          <div class="flex gap-sm">
            <button class="btn btn-ghost" @click="exportSkatersToCSV">
              📥 Export CSV
            </button>
            <button
              class="btn btn-primary"
              @click="showAddPersonModal = 'skater'"
            >
              ➕ Add Skater
            </button>
          </div>
        </div>
        <div class="roster-grid">
          <div
            v-for="skater in skaters"
            :key="skater.id"
            class="skater-card card"
            :class="{ 'skater-inactive': skater.active === false }"
          >
            <div class="skater-card-header">
              <div class="flex items-center gap-sm">
                <div class="skater-number-badge">{{ skater.number }}</div>
                <span
                  v-if="skater.active === false"
                  class="badge badge-danger btn-xs"
                  >Inactive</span
                >
              </div>
              <div class="flex gap-sm">
                <button
                  class="btn-icon"
                  @click="startEditSkater(skater)"
                  title="Edit skater"
                >
                  ✏️
                </button>
                <button
                  class="btn-icon btn-danger"
                  @click="removeSkater(skater.id)"
                  title="Remove skater"
                >
                  🗑️
                </button>
              </div>
            </div>
            <h3 class="mb-md">{{ skater.derbyName }}</h3>
            <div class="guardian-contact">
              <p class="text-xs color-tertiary">
                Guardian: {{ skater.guardianName }}
              </p>
              <a :href="'tel:' + skater.guardianPhone" class="tel-link">{{
                skater.guardianPhone
              }}</a>
            </div>
          </div>
        </div>
      </div>

      <!-- Settings View -->
      <div v-if="activeView === 'settings'" class="view-container">
        <div class="view-header">
          <h2>⚙️ Application Settings</h2>
        </div>

        <div class="card max-w-md">
          <h3 class="mb-lg">Cloud Synchronization</h3>
          <p class="mb-lg color-tertiary">
            Connect to a remote CouchDB instance to synchronize your data across
            devices.
          </p>

          <div class="input-group">
            <label>CouchDB URL</label>
            <input
              v-model="couchDbUrl"
              type="password"
              placeholder="https://user:pass@your-couchdb-host/database"
              @change="setupSync"
              pattern="https://.+"
              title="Please enter a valid HTTPS CouchDB URL, e.g. https://user:pass@your-couchdb-host/database"
              autocomplete="off"
              spellcheck="false"
            />
            <p class="text-xs color-tertiary mt-xs">
              Include credentials if your database is protected.
            </p>
          </div>

          <div
            class="mt-xl p-md rounded-md bg-tertiary flex items-center justify-between"
          >
            <div class="flex items-center gap-md">
              <div :class="['status-dot-large', syncStatus]"></div>
              <div>
                <div class="font-bold uppercase text-xs">Sync Status</div>
                <div class="text-sm">
                  {{
                    syncStatus === "syncing"
                      ? "Active"
                      : syncStatus === "paused"
                        ? "Paused (Retrying)"
                        : syncStatus === "error"
                          ? "Connection Error"
                          : "Not Connected"
                  }}
                </div>
              </div>
            </div>
            <button class="btn btn-ghost btn-xs" @click="setupSync">
              Retry Connection
            </button>
          </div>

          <div
            v-if="syncError"
            class="mt-md p-md bg-danger-soft border-danger rounded-md text-sm text-danger"
          >
            <strong>Error:</strong> {{ syncError }}
          </div>
        </div>

        <div class="card mt-xl max-w-md">
          <h3 class="mb-lg">Data Management</h3>
          <p class="mb-lg color-tertiary">
            Manage your local database instance.
          </p>
          <div class="flex gap-md">
            <button class="btn btn-ghost" @click="exportSkatersToCSV">
              Backup Roster (CSV)
            </button>
            <button class="btn btn-ghost" @click="exportAttendanceToCSV">
              Backup Attendance (CSV)
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Modals (Add Person) -->
    <div
      v-if="showAddPersonModal"
      class="modal-overlay"
      @click.self="showAddPersonModal = null"
    >
      <div class="modal card-elevated">
        <h2 class="mb-lg">
          Add New {{ showAddPersonModal === "skater" ? "Skater" : "Coach" }}
        </h2>
        <div v-if="showAddPersonModal === 'skater'" class="input-group">
          <label>Guardian Name</label>
          <input
            v-model="newSkater.guardianName"
            type="text"
            placeholder="Adult contact name"
          />
        </div>
        <div v-if="showAddPersonModal === 'skater'" class="input-group">
          <label>Guardian Phone</label>
          <input
            v-model="newSkater.guardianPhone"
            type="text"
            placeholder="Phone number"
          />
        </div>
        <div class="input-group">
          <label>Derby Name</label>
          <input
            v-model="
              (showAddPersonModal === 'skater' ? newSkater : newCoach).derbyName
            "
            type="text"
          />
        </div>
        <div class="input-group">
          <label>Jersey #</label>
          <input
            v-model="
              (showAddPersonModal === 'skater' ? newSkater : newCoach).number
            "
            type="text"
          />
        </div>
        <div v-if="showAddPersonModal === 'coach'" class="input-group">
          <input v-model="newCoach.role" type="text" />
        </div>
        <div
          v-if="showAddPersonModal === 'skater'"
          class="check-item mb-lg"
          @click="newSkater.active = !newSkater.active"
        >
          <div
            class="checkbox"
            :class="{ checked: newSkater.active !== false }"
          ></div>
          <span>Active (Shows on Sign-in List)</span>
        </div>
        <div class="modal-actions">
          <button class="btn btn-ghost" @click="showAddPersonModal = null">
            Cancel
          </button>
          <button
            class="btn btn-primary"
            @click="showAddPersonModal === 'skater' ? addSkater() : addCoach()"
          >
            Save
          </button>
        </div>
      </div>
    </div>

    <!-- New Session Modal -->
    <div
      v-if="showNewSessionModal"
      class="modal-overlay"
      @click.self="showNewSessionModal = false"
    >
      <div class="modal modal-large card-elevated">
        <h2>📋 Record Practice Session</h2>
        <div class="flex gap-md mt-lg">
          <div class="input-group flex-1">
            <label>Date</label>
            <input v-model="sessionDate" type="date" />
          </div>
          <div class="input-group flex-2">
            <label>Notes</label>
            <input
              v-model="sessionNotes"
              type="text"
              placeholder="e.g. Scrimmage day"
            />
          </div>
        </div>

        <h3 class="mt-lg mb-md">Verify Attendance</h3>
        <div class="attendance-checklist-split">
          <div class="checklist-section">
            <h4>Coaches</h4>
            <div
              v-for="coach in coaches"
              :key="coach.id"
              class="check-item"
              @click="
                currentCoachAttendance[coach.id] =
                  !currentCoachAttendance[coach.id]
              "
            >
              <div
                class="checkbox"
                :class="{ checked: currentCoachAttendance[coach.id] }"
              ></div>
              <span>{{ coach.derbyName }}</span>
            </div>
          </div>
          <div class="checklist-section">
            <h4>Skaters</h4>
            <div
              v-for="skater in activeSkaters"
              :key="skater.id"
              class="check-item"
              @click="
                currentSkaterAttendance[skater.id] =
                  !currentSkaterAttendance[skater.id]
              "
            >
              <div
                class="checkbox"
                :class="{ checked: currentSkaterAttendance[skater.id] }"
              ></div>
              <span>{{ skater.derbyName }}</span>
            </div>
          </div>
        </div>

        <div class="modal-actions">
          <button class="btn btn-ghost" @click="showNewSessionModal = false">
            Cancel
          </button>
          <button class="btn btn-primary" @click="saveSession">
            Save Session
          </button>
        </div>
      </div>
    </div>
    <!-- Edit Skater Modal -->
    <div
      v-if="editingSkater"
      class="modal-overlay"
      @click.self="editingSkater = null"
    >
      <div class="modal card-elevated">
        <h2 class="mb-lg">✏️ Edit Skater</h2>
        <div class="input-group">
          <label>Derby Name</label>
          <input v-model="editSkaterForm.derbyName" type="text" />
        </div>
        <div class="input-group">
          <label>Jersey #</label>
          <input v-model="editSkaterForm.number" type="text" />
        </div>
        <div class="input-group">
          <label>Guardian Name</label>
          <input v-model="editSkaterForm.guardianName" type="text" />
        </div>
        <div class="input-group">
          <label>Guardian Phone</label>
          <input v-model="editSkaterForm.guardianPhone" type="text" />
        </div>
        <div
          class="check-item mb-lg"
          @click="editSkaterForm.active = !editSkaterForm.active"
        >
          <div
            class="checkbox"
            :class="{ checked: editSkaterForm.active !== false }"
          ></div>
          <span>Active (Shows on Sign-in List)</span>
        </div>

        <!-- Skater History Display -->
        <div
          v-if="editSkaterForm.history && editSkaterForm.history.length > 0"
          class="mt-lg p-md history-panel"
        >
          <h4 class="text-xs color-tertiary uppercase mb-sm">
            📜 Previous Identities
          </h4>
          <div
            v-for="(h, i) in editSkaterForm.history"
            :key="i"
            class="text-xs mb-xs flex justify-between history-item"
          >
            <span
              >{{ h.derbyName }}
              <span class="color-tertiary">#{{ h.number }}</span></span
            >
            <span class="color-tertiary">{{ h.date }}</span>
          </div>
        </div>

        <div class="modal-actions">
          <button class="btn btn-ghost" @click="editingSkater = null">
            Cancel
          </button>
          <button class="btn btn-primary" @click="saveEditSkater">
            Save Changes
          </button>
        </div>
      </div>
    </div>
    <!-- Edit Coach Modal -->
    <div
      v-if="editingCoach"
      class="modal-overlay"
      @click.self="editingCoach = null"
    >
      <div class="modal card-elevated">
        <h2 class="mb-lg">✏️ Edit Coach</h2>
        <div class="input-group">
          <label>Real Name</label>
          <input v-model="editCoachForm.name" type="text" />
        </div>
        <div class="input-group">
          <label>Derby Name</label>
          <input v-model="editCoachForm.derbyName" type="text" />
        </div>
        <div class="input-group">
          <label>Jersey # / ID</label>
          <input v-model="editCoachForm.number" type="text" />
        </div>
        <div class="input-group">
          <label>Role</label>
          <input v-model="editCoachForm.role" type="text" />
        </div>
        <div class="modal-actions">
          <button class="btn btn-ghost" @click="editingCoach = null">
            Cancel
          </button>
          <button class="btn btn-primary" @click="saveEditCoach">
            Save Changes
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Dashboard Styles */
.dashboard-grid {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: var(--spacing-xl);
}

.public-section {
  min-height: 500px;
}

.section-badge {
  display: inline-block;
  padding: 4px 12px;
  background: var(--primary-glow);
  color: var(--primary-light);
  border-radius: var(--radius-full);
  font-size: 0.75rem;
  font-weight: 800;
  text-transform: uppercase;
  margin-bottom: var(--spacing-md);
}

.skater-attendance-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
  gap: var(--spacing-md);
}

.skater-status-cell {
  background: var(--bg-tertiary);
  padding: var(--spacing-md);
  border-radius: var(--radius-md);
  border: 1px solid var(--border-color);
  text-align: center;
  position: relative;
  transition: all var(--transition-base);
  opacity: 0.6;
}

.skater-status-cell.interactive {
  cursor: pointer;
}

.skater-status-cell.interactive:hover {
  transform: translateY(-2px);
  border-color: var(--primary);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  opacity: 0.8;
}

.skater-status-cell.present {
  opacity: 1;
  border-color: var(--success);
  background: hsla(142, 76%, 56%, 0.1);
  box-shadow: 0 0 15px hsla(142, 76%, 56%, 0.1);
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--danger);
  position: absolute;
  top: 10px;
  right: 10px;
}

.present .status-dot {
  background: var(--success);
  box-shadow: 0 0 8px var(--success);
}

.cell-number {
  font-size: 1.5rem;
  font-weight: 800;
  margin-bottom: 4px;
}

.cell-name {
  font-size: 0.8rem;
  color: var(--text-secondary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.league-highlights {
  display: flex;
  gap: var(--spacing-lg);
}

.highlight-card {
  flex: 1;
  text-align: center;
  padding: var(--spacing-xl);
}

.highlight-icon {
  font-size: 2.5rem;
  margin-bottom: 10px;
}

.highlight-card h3 {
  font-size: 2.5rem;
  background: linear-gradient(135deg, var(--primary), var(--secondary));
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.tel-link {
  color: var(--primary-light);
  text-decoration: none;
  font-weight: 600;
  font-size: 0.9rem;
  transition: all var(--transition-base);
}

.tel-link:hover {
  color: var(--secondary);
  text-decoration: underline;
}

.text-xs {
  font-size: 0.75rem;
}
.color-tertiary {
  color: var(--text-tertiary);
}

/* Internal Utils */
.coach-badge {
  background: linear-gradient(
    135deg,
    var(--accent),
    var(--accent-light)
  ) !important;
}

.coach-number {
  background: var(--accent) !important;
}

.attendance-item.absent {
  opacity: 0.5;
}

.attendance-checklist-split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-xl);
  max-height: 300px;
  overflow-y: auto;
}

.check-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px;
  cursor: pointer;
  border-bottom: 1px solid var(--border-color);
}

.checkbox {
  width: 20px;
  height: 20px;
  border: 2px solid var(--border-color);
  border-radius: 4px;
}

.checkbox.checked {
  background: var(--success);
  border-color: var(--success);
}

/* Kiosk Styles */
.kiosk-banner {
  background: var(--primary);
  color: white;
  padding: 12px 24px;
  border-radius: var(--radius-lg);
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--spacing-xl);
  box-shadow: 0 4px 20px var(--primary-glow);
}

.pulse-dot {
  width: 10px;
  height: 10px;
  background: white;
  border-radius: 50%;
  box-shadow: 0 0 10px white;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% {
    transform: scale(0.95);
    box-shadow: 0 0 0 0 rgba(255, 255, 255, 0.7);
  }
  70% {
    transform: scale(1);
    box-shadow: 0 0 0 10px rgba(255, 255, 255, 0);
  }
  100% {
    transform: scale(0.95);
    box-shadow: 0 0 0 0 rgba(255, 255, 255, 0);
  }
}

.pointer {
  cursor: pointer;
}
.btn-xs {
  padding: 4px 8px;
  font-size: 0.7rem;
}

/* Standard Header/Nav */
.header {
  margin-bottom: 2rem;
}
.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.logo-section {
  display: flex;
  align-items: center;
  gap: 1rem;
}
.logo-icon {
  font-size: 3rem;
}
.header-stats {
  display: flex;
  gap: 1rem;
}
.stat-pill {
  background: var(--bg-secondary);
  padding: 0.5rem 1rem;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.stat-value {
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--primary-light);
}
.stat-label {
  font-size: 0.7rem;
  color: var(--text-tertiary);
  text-transform: uppercase;
}

.nav-tabs {
  display: flex;
  gap: 10px;
  margin-bottom: 2rem;
  background: var(--bg-secondary);
  padding: 5px;
  border-radius: 15px;
}
.nav-tab {
  flex: 1;
  padding: 12px;
  border: none;
  background: transparent;
  color: var(--text-secondary);
  cursor: pointer;
  border-radius: 10px;
  font-weight: 600;
}
.nav-tab.active {
  background: var(--primary);
  color: white;
}

.view-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}
.roster-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1rem;
}
.skater-card {
  text-align: center;
}
.skater-card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}
.skater-number-badge {
  padding: 4px 10px;
  background: var(--primary);
  border-radius: 8px;
  font-weight: 800;
}

.stats-table {
  width: 100%;
  border-collapse: collapse;
}
.stats-table th {
  text-align: left;
  padding: 1rem;
  border-bottom: 2px solid var(--border-color);
  font-size: 0.8rem;
  color: var(--text-tertiary);
}
.stats-table td {
  padding: 1rem;
  border-bottom: 1px solid var(--border-color);
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}
.modal {
  background: var(--bg-secondary);
  padding: 2rem;
  border-radius: 20px;
  width: 500px;
}
.modal-large {
  width: 700px;
}
.modal-actions {
  margin-top: 2rem;
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
}

@media (max-width: 900px) {
  .dashboard-grid {
    grid-template-columns: 1fr;
  }
  .league-highlights {
    flex-direction: column;
  }
}
.history-panel {
  background: var(--bg-tertiary);
  border-radius: var(--radius-md);
  border: 1px solid var(--border-color);
  max-height: 150px;
  overflow-y: auto;
}

.history-item {
  padding: 4px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.history-item:last-child {
  border-bottom: none;
}

.max-w-md {
  max-width: 600px;
}
.bg-danger-soft {
  background: hsla(0, 84%, 60%, 0.1);
}
.border-danger {
  border: 1px solid var(--danger);
}
.rounded-md {
  border-radius: var(--radius-md);
}
.font-bold {
  font-weight: 700;
}
.text-sm {
  font-size: 0.9rem;
}
.mt-xs {
  margin-top: 4px;
}

.status-dot-large {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--text-tertiary);
}
.status-dot-large.syncing {
  background: var(--success);
  box-shadow: 0 0 10px var(--success);
  animation: pulse-sync 2s infinite;
}
.status-dot-large.error {
  background: var(--danger);
  box-shadow: 0 0 10px var(--danger);
}

@keyframes pulse-sync {
  0% {
    opacity: 1;
  }
  50% {
    opacity: 0.4;
  }
  100% {
    opacity: 1;
  }
}

.skater-inactive {
  opacity: 0.6;
  filter: grayscale(0.8);
}
.skater-inactive:hover {
  opacity: 0.9;
  filter: grayscale(0.2);
}
</style>
