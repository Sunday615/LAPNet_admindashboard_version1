<template>
  <!-- ✅ IMPORTANT: ไม่ต้องมี .app/.tech wrapper เพราะ App.vue ทำให้แล้ว -->
  <section ref="rootEl" class="chatAdmin">
    <!-- header -->
    <header ref="headEl" class="topbar js-reveal">
      <div class="headline">
        <div class="kicker">
          <span class="kDot"></span>
          Admin • MemberBank Chat
        </div>

        <h1 class="title">Inbox</h1>

        <p class="subtitle">
          Realtime chat with each bankcode
          <span class="dotSep">•</span>
          total <b class="mono">{{ filteredBanks.length }}</b>
          <span class="dotSep">•</span>
          unread <b class="mono">{{ totalUnread }}</b>
          <span class="dotSep">•</span>
          socket
          <b class="mono" :class="{ ok: socketStatus === 'connected', bad: socketStatus !== 'connected' }">
            {{ socketStatus }}
          </b>
        </p>
      </div>

      <div class="actions">
        <div class="pill" :class="{ ok: socketStatus === 'connected', bad: socketStatus !== 'connected' }">
          <span class="dot" aria-hidden="true"></span>
          <span class="mono">{{ socketStatus }}</span>
        </div>

        <button
          class="btn ghost"
          type="button"
          @click="reloadAll(true)"
          :disabled="loading"
          @mouseenter="btnHover($event, true)"
          @mouseleave="btnHover($event, false)"
        >
          <span class="btnIcon" :class="{ spin: loading }">⟲</span>
          Refresh
        </button>
      </div>
    </header>

    <div class="grid">
      <!-- LEFT: list -->
      <aside class="left js-reveal">
        <div class="leftTop">
          <div class="field">
            <div class="label">Search bankcode</div>

            <div class="searchRow">
              <input v-model.trim="q" class="input" placeholder="Search…" @keydown.enter.prevent />
              <button
                v-if="q"
                class="btn tiny"
                type="button"
                @click="q = ''"
                title="Clear"
                @mouseenter="btnHover($event, true)"
                @mouseleave="btnHover($event, false)"
              >
                <i class="fa-solid fa-xmark"></i>
              </button>
            </div>
          </div>

          <div class="miniRow">
            <div class="mini">
              <span class="muted">Unread</span>
              <b class="mono">{{ totalUnread }}</b>
            </div>
            <div class="mini">
              <span class="muted">Active</span>
              <b class="mono">{{ active?.bankcode || "-" }}</b>
            </div>
          </div>

          <div v-if="deleteError" class="flashError">
            <i class="fa-solid fa-triangle-exclamation"></i>
            <span>{{ deleteError }}</span>
          </div>
        </div>

        <div class="list">
          <div v-if="bankError" class="state err">
            <i class="fa-solid fa-triangle-exclamation"></i>
            <div>
              <div class="stateTitle">Load inbox failed</div>
              <div class="stateMsg">{{ bankError }}</div>
            </div>
          </div>

          <div v-else-if="loading && banks.length === 0" class="state">
            <span class="spinner" aria-hidden="true"></span>
            Loading inbox…
          </div>

          <template v-else>
            <div v-if="filteredBanks.length === 0" class="state">
              <i class="fa-regular fa-folder-open"></i>
              No conversations
            </div>

            <div
              v-for="b in filteredBanks"
              :key="b._key"
              class="itemRow"
            >
              <button
                type="button"
                class="item"
                :class="{ active: active?.conversation_id === b.conversation_id }"
                @click="openConversation(b)"
                @mouseenter="itemHover($event, true, b)"
                @mouseleave="itemHover($event, false, b)"
              >
                <div class="itemTop">
                  <div class="bank">
                    <i class="fa-solid fa-building-columns"></i>
                    <span class="mono">{{ b.bankcode }}</span>
                  </div>

                  <div class="itemTopRight">
                    <span v-if="hasUnreadOrNew(b)" class="newChip">New</span>
                    <div v-if="Number(b.unread_count) > 0" class="badge mono">
                      {{ b.unread_count > 99 ? "99+" : b.unread_count }}
                    </div>
                  </div>
                </div>

                <div class="preview">
                  {{ b.last_preview || "—" }}
                </div>

                <div class="meta">
                  <span class="muted mono">#{{ b.conversation_id || "-" }}</span>
                  <span class="dotSep">•</span>
                  <span class="muted">{{ formatTime(b.last_message_at || b.updated_at) }}</span>
                </div>
              </button>

              <button
                class="itemDelete"
                type="button"
                :title="`Delete ${b.bankcode || 'conversation'}`"
                :aria-label="`Delete ${b.bankcode || 'conversation'}`"
                :disabled="isDeletingConversation(b)"
                @click.stop="confirmDeleteConversation(b)"
                @mouseenter="btnHover($event, true)"
                @mouseleave="btnHover($event, false)"
              >
                <i class="fa-solid" :class="isDeletingConversation(b) ? 'fa-spinner fa-spin' : 'fa-trash'"></i>
              </button>
            </div>
          </template>
        </div>
      </aside>

      <!-- RIGHT: chat room -->
      <main class="right js-reveal">
        <div class="roomTop">
          <div class="roomTitle">
            <i class="fa-solid fa-comments"></i>
            <span>ChatRoom</span>
          </div>

          <div class="roomActions">
            <div class="roomMeta">
              <span class="muted">Bankcode</span>
              <b class="mono">{{ active?.bankcode || "-" }}</b>
              <span class="dotSep">•</span>
              <span class="muted">Conversation</span>
              <b class="mono">{{ active?.conversation_id || "-" }}</b>
            </div>

            <button
              class="btn tiny ghost danger"
              type="button"
              @click="confirmDeleteConversation(active)"
              :disabled="!active || isDeletingConversation(active)"
              @mouseenter="btnHover($event, true)"
              @mouseleave="btnHover($event, false)"
            >
              <i class="fa-solid" :class="isDeletingConversation(active) ? 'fa-spinner fa-spin' : 'fa-trash'"></i>
              Delete
            </button>

            <button
              class="btn tiny ghost"
              type="button"
              @click="reloadActive"
              :disabled="!active || msgLoading"
              @mouseenter="btnHover($event, true)"
              @mouseleave="btnHover($event, false)"
            >
              <i class="fa-solid fa-arrows-rotate"></i>
            </button>
          </div>
        </div>

        <div ref="msgListEl" class="msgs">
          <div v-if="msgError" class="state err big">
            <i class="fa-solid fa-triangle-exclamation"></i>
            <div>
              <div class="stateTitle">Load messages failed</div>
              <div class="stateMsg">{{ msgError }}</div>
            </div>
          </div>

          <div v-else-if="!active" class="state big">
            <i class="fa-regular fa-message"></i>
            Select a bank on the left to start chatting
          </div>

          <div v-else-if="msgLoading && messages.length === 0" class="state big">
            <span class="spinner" aria-hidden="true"></span>
            Loading messages…
          </div>

          <template v-else>
            <div v-if="messages.length === 0" class="state big">
              <i class="fa-regular fa-message"></i>
              No messages yet
            </div>

            <div
              v-for="m in messages"
              :key="m._key"
              class="row"
              :class="{ me: isMe(m), bank: !isMe(m) }"
            >
              <div class="bubble">
                <div class="bubbleTop">
                  <span class="who">
                    <i v-if="isMe(m)" class="fa-solid fa-user-shield"></i>
                    <i v-else class="fa-solid fa-building-columns"></i>
                    {{ isMe(m) ? "Admin" : (active?.bankcode || "Bank") }}
                  </span>
                  <span class="time mono">{{ formatTime(m.created_at) }}</span>
                </div>

                <div class="body">{{ m.body }}</div>

                <div v-if="m._pending" class="hint mono">sending…</div>
                <div v-else-if="m._failed" class="hint bad mono">failed — retry</div>
              </div>
            </div>
          </template>
        </div>

        <div class="composer">
          <textarea
            v-model="draft"
            class="input"
            placeholder="Type message to bank… (Enter to send, Shift+Enter new line)"
            rows="2"
            :disabled="!active"
            @keydown.enter.prevent="onEnter"
          ></textarea>

          <button
            class="btn primary"
            type="button"
            @click="send"
            :disabled="!canSend"
            @mouseenter="btnHover($event, true)"
            @mouseleave="btnHover($event, false)"
          >
            <i class="fa-solid fa-paper-plane"></i>
            Send
          </button>
        </div>

        <div class="foot muted">
          Dev auth:
          <span class="mono">x-role: admin</span>
          <span class="dotSep">•</span>
          socket auth: <span class="mono">role=admin</span>
        </div>
      </main>
    </div>

    <Teleport to="body">
      <div v-if="confirmOpen" class="confirmOverlay" @click.self="closeDeleteConfirm()">
        <div ref="confirmEl" class="confirmCard danger">
          <div class="confirmIcon">
            <div class="skull">
              <i class="fa-solid fa-trash-can"></i>
            </div>
            <span class="ring ringA"></span>
            <span class="ring ringB"></span>
          </div>

          <div class="confirmTitle">Delete Chat Box?</div>

          <div class="confirmText">
            You are about to delete:
            <b class="confirmName">{{ confirmDeleteName }}</b>

            <div class="confirmMeta">
              Conversation <span class="mono">#{{ confirmDeleteConversationId }}</span>
            </div>

            <div class="confirmHint">
              This action will remove the conversation from the admin inbox and cannot be undone.
            </div>
          </div>

          <div class="confirmActions">
            <button class="cBtn ghost" type="button" @click="closeDeleteConfirm()" :disabled="confirmLoading">
              Cancel
            </button>

            <button class="cBtn danger" type="button" @click="proceedDeleteConversation" :disabled="confirmLoading">
              <span v-if="confirmLoading" class="miniSpin"></span>
              <span>{{ confirmLoading ? "Deleting..." : "Yes, Delete" }}</span>
            </button>
          </div>
        </div>
      </div>
    </Teleport>
  </section>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref } from "vue";
import { io } from "socket.io-client";
import gsap from "gsap";

/* -----------------------------
  API base (from .env only)
----------------------------- */
const API_BASE = String(import.meta.env.VITE_API_BASE_URL || "").trim().replace(/\/+$/, "");
const API_ORIGIN = API_BASE.replace(/\/api$/i, "");
if (!API_BASE) console.warn("[mainnotification] Missing VITE_API_BASE_URL in .env");

const ADMIN_CHAT_SUMMARY_KEY = "lapnet_admin_chat_summary_v1";
const ADMIN_CHAT_SEEN_KEY = "lapnet_admin_chat_seen_v1";
const ADMIN_CHAT_OPEN_TARGET_KEY = "lapnet_admin_chat_open_target_v1";

function readSeenMap() {
  try {
    const raw = localStorage.getItem(ADMIN_CHAT_SEEN_KEY);
    return raw ? JSON.parse(raw) : {};
  } catch {
    return {};
  }
}

function writeSeenMap(map) {
  try {
    localStorage.setItem(ADMIN_CHAT_SEEN_KEY, JSON.stringify(map || {}));
  } catch {}
}

function toTs(value) {
  const ts = new Date(value).getTime();
  return Number.isFinite(ts) ? ts : 0;
}

function markConversationSeen(conversationId, latestAt = null) {
  const cid = String(conversationId || "").trim();
  if (!cid) return;
  const seenMap = readSeenMap();
  seenMap[cid] = toTs(latestAt) || Date.now();
  writeSeenMap(seenMap);
}

function persistSharedChatSummary() {
  try {
    const payload = banks.map((b) => ({
      bankcode: b.bankcode,
      conversation_id: Number(b.conversation_id || 0),
      unread_count: Number(b.unread_count || 0),
      last_preview: b.last_preview || "",
      last_message_at: b.last_message_at || b.updated_at || null,
      updated_at: b.updated_at || null,
    }));
    localStorage.setItem(ADMIN_CHAT_SUMMARY_KEY, JSON.stringify(payload));
  } catch {}
}

function consumePendingOpenTarget() {
  try {
    const raw = localStorage.getItem(ADMIN_CHAT_OPEN_TARGET_KEY);
    if (!raw) return null;
    localStorage.removeItem(ADMIN_CHAT_OPEN_TARGET_KEY);
    return JSON.parse(raw);
  } catch {
    return null;
  }
}

function joinBaseAndPath(baseUrl, path) {
  const b = String(baseUrl || "").trim().replace(/\/+$/, "");
  let p = String(path || "").trim();
  if (!p) return b;
  if (!p.startsWith("/")) p = `/${p}`;
  // Avoid duplicate "/api" when base already ends with "/api"
  if (/\/api$/i.test(b) && /^\/api\//i.test(p)) p = p.slice(4);
  return b ? `${b}${p}` : p;
}

const API = (p = "") => {
  const s = String(p || "").trim();
  if (!s) return API_BASE;
  if (/^https?:\/\//i.test(s)) return s;
  if (!API_BASE) return s.startsWith("/") ? s : `/${s}`;
  return joinBaseAndPath(API_BASE, s);
};

async function readResponse(res) {
  const text = await res.text().catch(() => "");
  let json = null;
  try {
    json = text ? JSON.parse(text) : null;
  } catch {
    json = null;
  }
  return { res, text, json };
}

function buildConversationDeletePayload(item) {
  const conversationId = String(item?.conversation_id || "").trim();
  const bankcode = String(item?.bankcode || "").trim();
  return {
    id: conversationId,
    conversation_id: conversationId,
    conversationId: conversationId,
    bankcode,
    bank_code: bankcode,
  };
}


// state
const loading = ref(false);
const bankError = ref("");
const msgLoading = ref(false);
const msgError = ref("");
const deleteBusyKey = ref("");
const deleteError = ref("");
const confirmOpen = ref(false);
const confirmLoading = ref(false);
const confirmTarget = ref(null);
const confirmEl = ref(null);

const q = ref("");
const banks = reactive([]); // list of conversations
const active = ref(null); // { bankcode, conversation_id, unread_count, ... }
const messages = reactive([]); // current room messages

const draft = ref("");
const msgListEl = ref(null);
const rootEl = ref(null);

const socketStatus = ref("disconnected"); // connecting | connected | disconnected
let socket = null;

// best effort pending map
const pendingMap = new Map(); // client_msg_id -> index

const filteredBanks = computed(() => {
  const s = q.value.trim().toLowerCase();
  if (!s) return banks;
  return banks.filter((b) => String(b.bankcode || "").toLowerCase().includes(s));
});

const totalUnread = computed(() => banks.reduce((sum, b) => sum + Number(b.unread_count || 0), 0));

const canSend = computed(() => !!active.value && socketStatus.value === "connected" && draft.value.trim().length > 0);
const confirmDeleteName = computed(() => String(confirmTarget.value?.bankcode || "").trim() || "this chat box");
const confirmDeleteConversationId = computed(() => String(confirmTarget.value?.conversation_id || "-").trim() || "-");

// helpers
function makeKey(obj) {
  return obj?.id ? `id:${obj.id}` : `c:${obj.client_msg_id || obj._tmp || Math.random().toString(16).slice(2)}`;
}
function getConversationKey(item) {
  return String(item?.conversation_id || item?.bankcode || "").trim();
}
function isDeletingConversation(item) {
  const key = getConversationKey(item);
  return !!key && deleteBusyKey.value === key;
}
function isMe(m) {
  return String(m.sender_role) === "admin";
}
function formatTime(dt) {
  try {
    if (!dt) return "-";
    const d = new Date(dt);
    if (Number.isNaN(d.getTime())) return "-";
    return d.toLocaleString(undefined, { hour: "2-digit", minute: "2-digit", day: "2-digit", month: "short" });
  } catch {
    return "-";
  }
}
function hasUnreadOrNew(bank) {
  if (!bank) return false;
  if (Number(bank.unread_count || 0) > 0) return true;
  const cid = String(bank.conversation_id || "").trim();
  if (!cid) return false;
  const seenMap = readSeenMap();
  const seenTs = Number(seenMap[cid] || 0);
  const latestTs = toTs(bank.last_message_at || bank.updated_at || null);
  return latestTs > 0 && latestTs > seenTs;
}
async function scrollToBottom() {
  await nextTick();
  const el = msgListEl.value;
  if (!el) return;
  el.scrollTop = el.scrollHeight;
}
async function animateLastRow() {
  await nextTick();
  const el = msgListEl.value?.querySelector?.(".row:last-child");
  if (!el) return;
  gsap.fromTo(el, { opacity: 0, y: 8 }, { opacity: 1, y: 0, duration: 0.22, ease: "power2.out" });
}
function uuid() {
  try {
    return crypto.randomUUID();
  } catch {
    return `c_${Date.now()}_${Math.random().toString(16).slice(2)}`;
  }
}
function bumpConversationToTop(conversationId) {
  const idx = banks.findIndex((b) => Number(b.conversation_id) === Number(conversationId));
  if (idx <= 0) return;
  const [it] = banks.splice(idx, 1);
  banks.unshift(it);
}

// -------- GSAP UI helpers --------
function btnHover(e, enter) {
  gsap.to(e.currentTarget, { y: enter ? -2 : 0, duration: 0.22, ease: "power2.out" });
}
function itemHover(e, enter, b) {
  if (b && active.value?.conversation_id === b.conversation_id) return;
  gsap.to(e.currentTarget, { y: enter ? -1 : 0, duration: 0.18, ease: "power2.out" });
}
function popIn(el, vars = {}) {
  if (!el) return;
  gsap.fromTo(
    el,
    {
      autoAlpha: 0,
      y: 16,
      scale: 0.985,
      transformPerspective: 900,
      rotateX: 8,
      filter: "blur(6px)",
    },
    {
      autoAlpha: 1,
      y: 0,
      scale: 1,
      rotateX: 0,
      filter: "blur(0px)",
      duration: 0.42,
      ease: "power3.out",
      overwrite: true,
      ...vars,
    }
  );
}
function revealIn() {
  const root = rootEl.value;
  if (!root) return;
  const q = gsap.utils.selector(root);
  const nodes = q(".js-reveal");
  gsap.killTweensOf(nodes);
  gsap.set(nodes, { opacity: 0, y: 12 });
  gsap.to(nodes, { opacity: 1, y: 0, stagger: 0.07, duration: 0.45, ease: "power3.out" });
}

// -------- REST --------
async function fetchBanks() {
  const res = await fetch(API("/api/chat/admin/banks"), {
    headers: { "x-role": "admin" },
  });
  if (!res.ok) {
    const t = await res.text().catch(() => "");
    throw new Error(`admin/banks failed (${res.status}): ${t || res.statusText}`);
  }
  const data = await res.json();
  const items = Array.isArray(data.items) ? data.items : [];

  banks.splice(0, banks.length);
  for (const it of items) {
    banks.push({
      bankcode: it.bankcode,
      conversation_id: Number(it.conversation_id || it.id || 0),
      unread_count: Number(it.unread_count || it.admin_unread || 0),
      last_preview: it.last_preview || it.last_message || "",
      last_message_at: it.last_message_at || it.last_at || null,
      updated_at: it.updated_at || null,
      _key: `${it.bankcode || "?"}:${it.conversation_id || it.id || Math.random()}`,
    });
  }

  persistSharedChatSummary();
}

async function ensureConversationByBankcode(bankcode) {
  const res = await fetch(API("/api/chat/conversations/ensure"), {
    method: "POST",
    headers: { "Content-Type": "application/json", "x-role": "admin" },
    body: JSON.stringify({ bankcode }),
  });
  if (!res.ok) {
    const t = await res.text().catch(() => "");
    throw new Error(`ensure failed (${res.status}): ${t || res.statusText}`);
  }
  const data = await res.json();
  const id = Number(data.conversation_id || 0);
  if (!id) throw new Error("ensure: conversation_id missing");
  return id;
}

async function loadMessages(conversationId) {
  const res = await fetch(API(`/api/chat/conversations/${conversationId}/messages?limit=200`), {
    headers: { "x-role": "admin" },
  });
  if (!res.ok) {
    const t = await res.text().catch(() => "");
    throw new Error(`messages failed (${res.status}): ${t || res.statusText}`);
  }
  const data = await res.json();
  const items = Array.isArray(data.items) ? data.items : [];

  messages.splice(0, messages.length);
  for (const m of items) {
    messages.push({ ...m, _pending: false, _failed: false, _key: makeKey(m) });
  }
  await scrollToBottom();
}

async function deleteConversationRequest(item) {
  const payload = buildConversationDeletePayload(item);
  const conversationId = String(payload.conversation_id || "").trim();
  const bankcode = String(payload.bankcode || "").trim();
  if (!conversationId && !bankcode) throw new Error("Missing conversation target");

  const headers = { "x-role": "admin" };
  const fd = new FormData();
  Object.entries(payload).forEach(([k, v]) => {
    if (String(v || "").trim()) fd.append(k, String(v));
  });

  const attempts = [];

  if (conversationId) {
    const idEnc = encodeURIComponent(conversationId);
    attempts.push({ url: API(`/api/chat/conversations/${idEnc}`), opt: { method: "DELETE", headers } });
    attempts.push({ url: API(`/api/chat/conversations/${idEnc}/delete`), opt: { method: "POST", headers } });
    attempts.push({ url: API(`/api/chat/admin/banks/${idEnc}`), opt: { method: "DELETE", headers } });
  }

  if (bankcode) {
    const bankEnc = encodeURIComponent(bankcode);
    attempts.push({ url: API(`/api/chat/admin/banks/${bankEnc}`), opt: { method: "DELETE", headers } });
    attempts.push({ url: API(`/api/chat/conversations?bankcode=${bankEnc}`), opt: { method: "DELETE", headers } });
  }

  attempts.push({
    url: API("/api/chat/conversations/delete"),
    opt: {
      method: "POST",
      headers: { ...headers, "Content-Type": "application/json" },
      body: JSON.stringify(payload),
    },
  });
  attempts.push({ url: API("/api/chat/conversations/delete"), opt: { method: "POST", headers, body: fd } });
  attempts.push({
    url: API("/api/chat/admin/banks/delete"),
    opt: {
      method: "POST",
      headers: { ...headers, "Content-Type": "application/json" },
      body: JSON.stringify(payload),
    },
  });
  attempts.push({ url: API("/api/chat/admin/banks/delete"), opt: { method: "POST", headers, body: fd } });

  let lastError = null;

  for (const attempt of attempts) {
    try {
      const out = await readResponse(await fetch(attempt.url, attempt.opt));
      const okFlag = out.json && typeof out.json.ok === "boolean" ? out.json.ok : true;

      if (out.res.ok && okFlag) return out.json ?? { ok: true };

      lastError = new Error(out.text || out.json?.message || `Delete failed (${out.res.status})`);
    } catch (e) {
      lastError = e;
    }
  }

  throw lastError || new Error("Delete failed");
}

function clearConversationStorage(item) {
  const conversationId = String(item?.conversation_id || "").trim();
  const bankcode = String(item?.bankcode || "").trim();

  if (conversationId) {
    const seenMap = readSeenMap();
    if (Object.prototype.hasOwnProperty.call(seenMap, conversationId)) {
      delete seenMap[conversationId];
      writeSeenMap(seenMap);
    }
  }

  try {
    const raw = localStorage.getItem(ADMIN_CHAT_OPEN_TARGET_KEY);
    if (!raw) return;
    const parsed = JSON.parse(raw);
    const sameId = conversationId && String(parsed?.conversation_id || "").trim() === conversationId;
    const sameBank = bankcode && String(parsed?.bankcode || "").trim() === bankcode;
    if (sameId || sameBank) localStorage.removeItem(ADMIN_CHAT_OPEN_TARGET_KEY);
  } catch {}
}

function removeConversationLocally(item) {
  const conversationId = Number(item?.conversation_id || 0);
  const bankcode = String(item?.bankcode || "").trim();
  const activeConversationId = Number(active.value?.conversation_id || 0);
  const activeBankcode = String(active.value?.bankcode || "").trim();
  const activeMatched =
    (conversationId && activeConversationId === conversationId) ||
    (!!bankcode && bankcode === activeBankcode);

  if (activeMatched && socket && socketStatus.value === "connected" && activeConversationId) {
    socket.emit("chat:leave", { conversation_id: activeConversationId }, () => {});
  }

  for (let i = banks.length - 1; i >= 0; i -= 1) {
    const row = banks[i];
    const sameId = conversationId && Number(row.conversation_id || 0) === conversationId;
    const sameBank = bankcode && String(row.bankcode || "").trim() === bankcode;
    if (sameId || sameBank) banks.splice(i, 1);
  }

  if (activeMatched) {
    active.value = null;
    draft.value = "";
    msgError.value = "";
    msgLoading.value = false;
    messages.splice(0, messages.length);
    pendingMap.clear();
  }

  clearConversationStorage(item);
  persistSharedChatSummary();
}

async function confirmDeleteConversation(item) {
  const key = getConversationKey(item);
  if (!item || !key) return;

  deleteError.value = "";
  confirmTarget.value = item;
  confirmOpen.value = true;
  confirmLoading.value = false;

  await nextTick();
  popIn(confirmEl.value, { y: 18, rotateX: 10, duration: 0.5 });
}

function closeDeleteConfirm(force = false) {
  if (!confirmOpen.value) return;
  if (confirmLoading.value && !force) return;

  const el = confirmEl.value;
  if (!el || force) {
    confirmOpen.value = false;
    confirmLoading.value = false;
    confirmTarget.value = null;
    return;
  }

  gsap.to(el, {
    autoAlpha: 0,
    y: 10,
    scale: 0.985,
    duration: 0.18,
    ease: "power2.inOut",
    onComplete: () => {
      confirmOpen.value = false;
      confirmLoading.value = false;
      confirmTarget.value = null;
    },
  });
}

async function proceedDeleteConversation() {
  const item = confirmTarget.value;
  const key = getConversationKey(item);
  if (!item || !key) return;

  deleteError.value = "";
  deleteBusyKey.value = key;
  confirmLoading.value = true;

  try {
    await deleteConversationRequest(item);
    removeConversationLocally(item);
    closeDeleteConfirm(true);
  } catch (e) {
    deleteError.value = e?.message || String(e);
    closeDeleteConfirm(true);
  } finally {
    if (deleteBusyKey.value === key) deleteBusyKey.value = "";
    confirmLoading.value = false;
  }
}

// -------- Socket --------
function connectSocket() {
  if (socket) {
    try { socket.disconnect(); } catch {}
    socket = null;
  }

  socketStatus.value = "connecting";

  socket = io(API_BASE, {
    transports: ["websocket"],
    auth: { role: "admin" },
  });

  socket.on("connect", () => {
    socketStatus.value = "connected";
    if (active.value?.conversation_id) {
      socket.emit("chat:join", { conversation_id: active.value.conversation_id }, () => {});
    }
  });

  socket.on("disconnect", () => {
    socketStatus.value = "disconnected";
  });

  socket.on("chat:error", (e) => {
    console.warn("chat:error", e);
  });

  // realtime message (เฉพาะห้องที่ admin join)
  socket.on("chat:new_message", async (msg) => {
    const cid = Number(msg?.conversation_id || 0);
    if (!cid) return;

    // update inbox list (preview/time + bump)
    const bi = banks.find((b) => Number(b.conversation_id) === cid);
    if (bi) {
      bi.last_preview = String(msg?.body || bi.last_preview || "");
      bi.last_message_at = msg?.created_at || bi.last_message_at || null;
      bumpConversationToTop(cid);
    }

    // ถ้าเป็นห้องที่เปิดอยู่ -> append/replace
    if (active.value?.conversation_id === cid) {
      const clientId = msg?.client_msg_id ? String(msg.client_msg_id) : null;

      if (clientId && pendingMap.has(clientId)) {
        const idx = pendingMap.get(clientId);
        if (typeof idx === "number" && messages[idx]) {
          messages[idx] = { ...msg, _pending: false, _failed: false, _key: makeKey(msg) };
        } else {
          messages.push({ ...msg, _pending: false, _failed: false, _key: makeKey(msg) });
        }
        pendingMap.delete(clientId);
      } else {
        const exists = messages.some(
          (m) => (m.id && m.id === msg.id) || (clientId && m.client_msg_id === clientId)
        );
        if (!exists) messages.push({ ...msg, _pending: false, _failed: false, _key: makeKey(msg) });
      }

      if (bi) {
        bi.unread_count = 0;
        markConversationSeen(cid, msg?.created_at || bi.last_message_at || null);
        persistSharedChatSummary();
      }
      await animateLastRow();
      await scrollToBottom();
      return;
    }

    // ห้องอื่น: เพิ่ม unread
    if (bi) {
      bi.unread_count = Number(bi.unread_count || 0) + 1;
      persistSharedChatSummary();
    }
  });

  // inbox update สำหรับ admin ทุกคน (ถ้า backend ส่ง event นี้)
  socket.on("chat:inbox_update", (u) => {
    const cid = Number(u?.conversation_id || 0);
    if (!cid) return;

    const bi = banks.find((b) => Number(b.conversation_id) === cid);
    if (bi) {
      bi.last_preview = String(u.last_preview || bi.last_preview || "");
      bi.last_message_at = u.last_at || bi.last_message_at || null;
      bumpConversationToTop(cid);

      if (active.value?.conversation_id !== cid) bi.unread_count = Number(bi.unread_count || 0) + 1;
      else {
        bi.unread_count = 0;
        markConversationSeen(cid, u.last_at || bi.last_message_at || null);
      }
      persistSharedChatSummary();
    } else {
      fetchBanks().catch(() => {});
    }
  });
}

// -------- actions --------
async function reloadAll(refreshActiveToo = false) {
  bankError.value = "";
  msgError.value = "";
  deleteError.value = "";
  loading.value = true;

  try {
    await fetchBanks();

    if (refreshActiveToo && active.value?.conversation_id) {
      // keep selection + clear unread
      const cid = Number(active.value.conversation_id);
      const bi = banks.find((b) => Number(b.conversation_id) === cid);
      if (bi) {
        active.value = { ...active.value, ...bi, unread_count: 0 };
        bi.unread_count = 0;
        markConversationSeen(cid, bi.last_message_at || bi.updated_at || null);
        persistSharedChatSummary();
      }
      await loadMessages(cid);
      if (socket && socketStatus.value === "connected") socket.emit("chat:join", { conversation_id: cid }, () => {});
    }
  } catch (e) {
    bankError.value = e?.message || String(e);
  } finally {
    loading.value = false;
  }
}

async function openConversation(item) {
  msgError.value = "";
  deleteError.value = "";
  msgLoading.value = true;

  try {
    const bankcode = String(item.bankcode || "").trim();
    let conversation_id = Number(item.conversation_id || 0);

    if (!conversation_id && bankcode) {
      conversation_id = await ensureConversationByBankcode(bankcode);
    }

    // leave previous room (best-effort)
    const prevCid = Number(active.value?.conversation_id || 0);
    if (socket && socketStatus.value === "connected" && prevCid && prevCid !== conversation_id) {
      socket.emit("chat:leave", { conversation_id: prevCid }, () => {});
    }

    active.value = { ...item, bankcode, conversation_id, unread_count: 0 };

    // set list unread = 0
    const bi =
      banks.find((b) => b.bankcode === bankcode) ||
      banks.find((b) => Number(b.conversation_id) === Number(conversation_id));

    if (bi) {
      bi.conversation_id = conversation_id;
      bi.unread_count = 0;
      bumpConversationToTop(conversation_id);
      markConversationSeen(conversation_id, bi.last_message_at || bi.updated_at || null);
      persistSharedChatSummary();
    }

    await loadMessages(conversation_id);

    // join socket room
    if (socket && socketStatus.value === "connected") {
      socket.emit("chat:join", { conversation_id }, () => {});
    }
  } catch (e) {
    msgError.value = e?.message || String(e);
  } finally {
    msgLoading.value = false;
  }
}

async function reloadActive() {
  if (!active.value?.conversation_id) return;
  msgError.value = "";
  msgLoading.value = true;
  try {
    await loadMessages(Number(active.value.conversation_id));
  } catch (e) {
    msgError.value = e?.message || String(e);
  } finally {
    msgLoading.value = false;
  }
}

async function send() {
  if (!canSend.value) return;

  const text = draft.value.trim();
  draft.value = "";

  const conversation_id = Number(active.value.conversation_id);
  const client_msg_id = uuid();

  const optimistic = {
    id: null,
    conversation_id,
    sender_role: "admin",
    sender_bankcode: null,
    body: text,
    client_msg_id,
    created_at: new Date().toISOString(),
    _pending: true,
    _failed: false,
    _tmp: client_msg_id,
  };
  optimistic._key = makeKey(optimistic);

  const idx = messages.push(optimistic) - 1;
  pendingMap.set(client_msg_id, idx);

  await animateLastRow();
  await scrollToBottom();

  socket?.emit("chat:send", { conversation_id, body: text, client_msg_id }, (ack) => {
    if (!ack?.ok) {
      const i = pendingMap.get(client_msg_id);
      if (typeof i === "number" && messages[i]) {
        messages[i]._pending = false;
        messages[i]._failed = true;
        messages[i]._key = makeKey(messages[i]);
      }
      pendingMap.delete(client_msg_id);
    }
  });

  // update preview in inbox immediately (best effort)
  const bi = banks.find((b) => Number(b.conversation_id) === conversation_id);
  if (bi) {
    bi.last_preview = text;
    bi.last_message_at = new Date().toISOString();
    bumpConversationToTop(conversation_id);
    markConversationSeen(conversation_id, bi.last_message_at);
    persistSharedChatSummary();
  }
}

function onEnter(e) {
  if (e.shiftKey) return;
  send();
}

// lifecycle
onMounted(async () => {
  await nextTick();
  revealIn();
  await reloadAll(false);

  const pendingTarget = consumePendingOpenTarget();
  if (pendingTarget?.conversation_id || pendingTarget?.bankcode) {
    const matched =
      banks.find((b) => Number(b.conversation_id) === Number(pendingTarget?.conversation_id || 0)) ||
      banks.find((b) => String(b.bankcode || "").trim() === String(pendingTarget?.bankcode || "").trim());
    if (matched) {
      await openConversation(matched);
    }
  }

  connectSocket();
});

onBeforeUnmount(() => {
  try { socket?.disconnect(); } catch {}
  socket = null;
});
</script>

<style scoped>
/* ใช้ theme vars จาก App.vue: --panel --stroke --txt --muted --blueA --blueB ... */
.mono{
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
}
.muted{ color: var(--muted); }
.dotSep{ margin: 0 10px; opacity: .5; }

.ok{ color: rgba(60,255,170,.95); }
.bad{ color: rgba(255,120,120,.95); }

.chatAdmin{
  display:flex;
  flex-direction: column;
  gap: 14px;
  height: calc(100vh - 40px);
  min-height: calc(100vh - 40px);
  overflow: hidden;
}

/* header */
.topbar{
  display:flex;
  align-items:flex-end;
  justify-content:space-between;
  gap: 14px;

  padding: 14px 16px;
  border-radius: 18px;
  background: var(--panel);
  border: 1px solid var(--stroke);
  backdrop-filter: blur(14px);
  box-shadow: 0 18px 44px rgba(0,0,0,.28);
}

.headline .kicker{
  display:flex;
  align-items:center;
  gap:10px;
  font-size: 12px;
  letter-spacing: .14em;
  text-transform: uppercase;
  color: var(--muted);
}
.kDot{
  width: 10px; height: 10px;
  border-radius: 999px;
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,.9), rgba(56,189,248,.95));
  box-shadow: 0 0 18px rgba(56,189,248,.25);
}

.title{
  margin: 6px 0 2px;
  font-size: 26px;
  line-height: 1.12;
  letter-spacing: .2px;
}
.subtitle{
  margin: 0;
  font-size: 13px;
  color: rgba(255,255,255,.72);
}

.actions{
  display:flex;
  align-items:center;
  gap: 10px;
}

.pill{
  display:flex;
  align-items:center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 999px;
  background: rgba(0,0,0,.22);
  border: 1px solid rgba(255,255,255,.10);
}
.pill .dot{
  width: 10px; height: 10px; border-radius: 999px;
  background: rgba(255,255,255,.35);
}
.pill.ok .dot{ background: rgba(60,255,170,.9); box-shadow: 0 0 18px rgba(60,255,170,.18); }
.pill.bad .dot{ background: rgba(255,93,93,.9); box-shadow: 0 0 18px rgba(255,93,93,.18); }

/* buttons */
.btn{
  display:inline-flex;
  align-items:center;
  gap:10px;
  padding: 10px 12px;
  border-radius: 14px;
  border: 1px solid rgba(255,255,255,.10);
  background: rgba(255,255,255,.06);
  color: rgba(255,255,255,.90);
  cursor:pointer;
  transition: background .18s ease, border-color .18s ease;
}
.btn:hover{
  background: rgba(255,255,255,.08);
  border-color: rgba(56,189,248,.22);
}
.btn:disabled{ opacity:.55; cursor:not-allowed; }
.btn.ghost{ background: rgba(0,0,0,.18); }
.btn.primary{
  background: linear-gradient(90deg, rgba(56,189,248,.16), rgba(99,102,241,.12));
  border-color: rgba(56,189,248,.22);
}
.btn.danger{
  background: linear-gradient(135deg, rgba(239,68,68,.18), rgba(127,29,29,.16));
  border-color: rgba(248,113,113,.24);
  color: rgba(255,236,236,.96);
  box-shadow: 0 12px 30px rgba(127,29,29,.14);
}
.btn.danger:hover{
  background: linear-gradient(135deg, rgba(239,68,68,.24), rgba(127,29,29,.18));
  border-color: rgba(248,113,113,.34);
}
.btn.tiny{
  padding: 9px 10px;
  border-radius: 12px;
}
.btnIcon.spin{ animation: spin .9s linear infinite; }
@keyframes spin{ to{ transform: rotate(360deg); } }

/* layout */
.grid{
  display:grid;
  grid-template-columns: 360px 1fr;
  gap: 14px;
  align-items: stretch;
  flex: 1;
  min-height: 0;
  overflow: hidden;
}

/* left panel */
.left, .right{
  border-radius: 18px;
  background: var(--panel);
  border: 1px solid var(--stroke);
  overflow: hidden;
  box-shadow: 0 18px 44px rgba(0,0,0,.26);
}

.left{
  display:flex;
  flex-direction: column;
  min-height: 0;
  height: 100%;
}

.leftTop{
  padding: 12px 12px 10px;
  border-bottom: 1px solid rgba(255,255,255,.08);
  background: rgba(0,0,0,.14);
}

.field .label{
  font-size: 12px;
  color: var(--muted);
  margin-bottom: 6px;
}

.searchRow{
  display:flex;
  gap: 8px;
  align-items:center;
}

.input{
  width: 100%;
  border-radius: 14px;
  padding: 10px 12px;
  background: rgba(255,255,255,.05);
  border: 1px solid rgba(255,255,255,.10);
  color: rgba(255,255,255,.92);
  outline: none;
  box-sizing: border-box;
}
.input:focus{
  border-color: rgba(56,189,248,.28);
  box-shadow: 0 0 0 4px rgba(56,189,248,.10);
}

.miniRow{
  display:flex;
  gap: 10px;
  margin-top: 10px;
}
.mini{
  flex:1;
  border-radius: 14px;
  padding: 10px 12px;
  background: rgba(0,0,0,.16);
  border: 1px solid rgba(255,255,255,.08);
  display:flex;
  justify-content:space-between;
  align-items:center;
}
.flashError{
  margin-top: 10px;
  padding: 10px 12px;
  border-radius: 14px;
  border: 1px solid rgba(255,93,93,.24);
  background: rgba(255,93,93,.08);
  color: rgba(255,228,228,.94);
  display:flex;
  align-items:flex-start;
  gap: 10px;
  font-size: 12px;
  line-height: 1.4;
}

/* inbox list */
.list{
  flex: 1;
  min-height: 0;
  padding: 10px;
  overflow: auto;
}
.list::-webkit-scrollbar{ width: 10px; }
.list::-webkit-scrollbar-thumb{ background: rgba(255,255,255,.08); border-radius: 999px; }

.itemRow{
  display:grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: 10px;
  align-items: center;
  margin-bottom: 10px;
}
.item{
  width: 100%;
  text-align: left;
  padding: 12px;
  border-radius: 16px;
  border: 1px solid rgba(255,255,255,.08);
  background: rgba(0,0,0,.16);
  color: rgba(255,255,255,.9);
  cursor:pointer;
  margin-bottom: 0;
  transition: border-color .18s ease, background .18s ease;
}
.item:hover{
  border-color: rgba(56,189,248,.18);
  background: rgba(0,0,0,.20);
}
.item.active{
  border-color: rgba(56,189,248,.24);
  background: linear-gradient(90deg, rgba(56,189,248,.12), rgba(99,102,241,.08));
}
.itemDelete{
  width: 50px;
  height: 50px;
  min-width: 50px;
  border-radius: 18px;
  border: 1px solid rgba(255,93,93,.22);
  background:
    radial-gradient(circle at 30% 20%, rgba(255,255,255,.12), transparent 46%),
    linear-gradient(180deg, rgba(127,29,29,.16), rgba(77,17,17,.18));
  color: rgba(255,236,236,.96);
  display:inline-flex;
  align-items:center;
  justify-content:center;
  align-self: center;
  cursor:pointer;
  box-shadow: 0 14px 30px rgba(0,0,0,.22);
  transition: transform .18s ease, background .18s ease, border-color .18s ease, color .18s ease, box-shadow .18s ease;
}
.itemDelete:hover{
  transform: translateY(-1px);
  background:
    radial-gradient(circle at 30% 20%, rgba(255,255,255,.15), transparent 48%),
    linear-gradient(180deg, rgba(127,29,29,.24), rgba(77,17,17,.24));
  border-color: rgba(255,93,93,.34);
  box-shadow: 0 18px 34px rgba(127,29,29,.20);
}
.itemDelete:disabled{
  opacity: .55;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}
.itemDelete i{ font-size: 15px; }

.itemTop{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap: 10px;
  margin-bottom: 8px;
}
.itemTopRight{
  display:flex;
  align-items:center;
  gap: 8px;
  flex-shrink: 0;
}
.bank{
  display:flex;
  align-items:center;
  gap: 10px;
  font-weight: 950;
}
.newChip{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  min-height: 22px;
  padding: 0 8px;
  border-radius: 999px;
  background: linear-gradient(135deg, rgba(255,93,93,.24), rgba(239,68,68,.18));
  border: 1px solid rgba(255,93,93,.34);
  color: rgba(255,235,235,.98);
  font-size: 11px;
  font-weight: 900;
  letter-spacing: .04em;
  text-transform: uppercase;
  box-shadow: 0 8px 20px rgba(255,93,93,.14);
}
.badge{
  min-width: 28px;
  height: 24px;
  padding: 0 8px;
  border-radius: 999px;
  background: rgba(255,93,93,.14);
  border: 1px solid rgba(255,93,93,.25);
  display:flex;
  align-items:center;
  justify-content:center;
  font-weight: 950;
}
.preview{
  color: rgba(255,255,255,.75);
  font-size: 13px;
  line-height: 1.35;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.meta{
  margin-top: 8px;
  font-size: 12px;
  color: rgba(255,255,255,.62);
}

/* right panel */
.right{
  display:flex;
  flex-direction: column;
  min-height: 0;
  height: 100%;
  overflow: hidden;
}

.roomTop{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap: 10px;
  flex-wrap: wrap;
  padding: 12px 14px;
  border-bottom: 1px solid rgba(255,255,255,.08);
  background: rgba(0,0,0,.14);
}
.roomTitle{
  display:flex;
  align-items:center;
  gap: 10px;
  font-weight: 950;
}
.roomMeta{
  font-size: 12px;
  color: rgba(255,255,255,.72);
}
.roomActions{
  margin-left: auto;
  display:flex;
  align-items:center;
  justify-content:flex-end;
  gap: 10px;
  flex-wrap: wrap;
}

.confirmOverlay {
  position: fixed;
  inset: 0;
  z-index: 10050;
  background: rgba(5, 9, 20, 0.74);
  backdrop-filter: blur(10px);
  display: grid;
  place-items: center;
  padding: 20px;
}
.confirmCard {
  width: min(520px, 95vw);
  border-radius: 22px;
  background: rgba(7, 14, 35, 0.88);
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 28px 90px rgba(0, 0, 0, 0.6);
  padding: 18px 18px 16px;
  position: relative;
  overflow: hidden;
  will-change: transform, opacity;
}
.confirmCard::before {
  content: "";
  position: absolute;
  inset: -2px;
  opacity: 0.18;
  filter: blur(16px);
  pointer-events: none;
  background: linear-gradient(
    90deg,
    rgba(239, 68, 68, 0.35),
    rgba(99, 102, 241, 0.22),
    rgba(56, 189, 248, 0.18),
    rgba(239, 68, 68, 0.35)
  );
}
.confirmIcon {
  width: 92px;
  height: 92px;
  border-radius: 999px;
  margin: 8px auto 10px;
  display: grid;
  place-items: center;
  position: relative;
}
.skull {
  width: 62px;
  height: 62px;
  border-radius: 18px;
  display: grid;
  place-items: center;
  position: relative;
  z-index: 2;
  background: rgba(239, 68, 68, 0.16);
  border: 1px solid rgba(239, 68, 68, 0.22);
  box-shadow: 0 18px 44px rgba(239, 68, 68, 0.14);
}
.skull i {
  font-size: 22px;
  color: rgba(239, 68, 68, 0.95);
}
.ring {
  position: absolute;
  border-radius: 999px;
  border: 1px solid rgba(239, 68, 68, 0.2);
  inset: 0;
  z-index: 1;
  animation: pulse 1.9s ease-in-out infinite;
}
.ringB {
  inset: -10px;
  opacity: 0.55;
  animation-delay: 0.35s;
}
.confirmTitle {
  text-align: center;
  font-weight: 950;
  font-size: 22px;
  color: rgba(255, 255, 255, 0.92);
  position: relative;
  z-index: 2;
}
.confirmText {
  margin-top: 8px;
  text-align: center;
  color: rgba(255, 255, 255, 0.72);
  font-weight: 850;
  position: relative;
  z-index: 2;
  line-height: 1.5;
}
.confirmName {
  display: inline-block;
  margin-left: 6px;
  color: rgba(255, 255, 255, 0.94);
}
.confirmMeta {
  margin-top: 8px;
  font-size: 12px;
  color: rgba(255,255,255,.62);
}
.confirmHint {
  margin-top: 8px;
  font-size: 12px;
  color: rgba(255, 255, 255, 0.58);
}
.confirmActions {
  margin-top: 14px;
  display: flex;
  gap: 10px;
  justify-content: center;
  position: relative;
  z-index: 2;
}
.cBtn {
  height: 42px;
  padding: 0 14px;
  border-radius: 14px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  background: rgba(255, 255, 255, 0.03);
  color: rgba(255, 255, 255, 0.84);
  font-weight: 950;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 10px;
  will-change: transform;
}
.cBtn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
.cBtn.ghost:hover {
  border-color: rgba(56, 189, 248, 0.18);
}
.cBtn.danger {
  border-color: rgba(239, 68, 68, 0.28);
  background: rgba(239, 68, 68, 0.12);
}
.cBtn.danger:hover {
  border-color: rgba(239, 68, 68, 0.5);
}
.miniSpin {
  width: 14px;
  height: 14px;
  border-radius: 999px;
  border: 2px solid rgba(255, 255, 255, 0.22);
  border-top-color: rgba(239, 68, 68, 0.95);
  animation: spin 0.75s linear infinite;
}
@keyframes pulse {
  0% {
    transform: scale(0.96);
    opacity: 0.55;
  }
  60% {
    transform: scale(1.05);
    opacity: 0.18;
  }
  100% {
    transform: scale(0.96);
    opacity: 0.55;
  }
}

/* messages */
.msgs{
  flex: 1;
  min-height: 0;
  padding: 14px;
  overflow: auto;
  scroll-behavior: smooth;
  overscroll-behavior: contain;
}
.msgs::-webkit-scrollbar{ width: 10px; }
.msgs::-webkit-scrollbar-thumb{ background: rgba(255,255,255,.08); border-radius: 999px; }

.row{ display:flex; margin: 10px 0; }
.row.me{ justify-content:flex-end; }
.row.bank{ justify-content:flex-start; }

.bubble{
  max-width: min(760px, 86%);
  border-radius: 16px;
  padding: 10px 12px;
  border: 1px solid rgba(255,255,255,.10);
  background: rgba(0,0,0,.22);
  box-shadow: 0 10px 30px rgba(0,0,0,.25);
}
.row.me .bubble{
  background: linear-gradient(135deg, rgba(99,102,241,.14), rgba(0,0,0,.16));
  border-color: rgba(99,102,241,.22);
}
.row.bank .bubble{
  background: linear-gradient(135deg, rgba(56,189,248,.14), rgba(0,0,0,.16));
  border-color: rgba(56,189,248,.22);
}

.bubbleTop{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap: 10px;
  margin-bottom: 6px;
}
.who{
  display:inline-flex;
  align-items:center;
  gap: 8px;
  font-weight: 950;
}
.time{ font-size: 12px; color: rgba(255,255,255,.55); }
.body{
  white-space: pre-wrap;
  word-break: break-word;
  line-height: 1.42;
  color: rgba(255,255,255,.92);
}
.hint{
  margin-top: 6px;
  font-size: 12px;
  color: rgba(255,255,255,.55);
}
.hint.bad{ color: rgba(255,120,120,.9); }

/* composer */
.composer{
  display:flex;
  gap: 10px;
  padding: 12px;
  border-top: 1px solid rgba(255,255,255,.08);
  background: rgba(0,0,0,.14);
}

/* state */
.state{
  padding: 18px;
  border-radius: 14px;
  background: rgba(0,0,0,.14);
  border: 1px dashed rgba(255,255,255,.14);
  display:flex;
  gap: 12px;
  align-items:flex-start;
  color: rgba(255,255,255,.82);
}
.state.big{ padding: 20px; }
.state.err{
  border-style: solid;
  border-color: rgba(255,93,93,.25);
  background: rgba(255,93,93,.06);
}
.stateTitle{ font-weight: 950; margin-bottom: 2px; }
.stateMsg{ color: rgba(255,255,255,.75); }

.spinner{
  width: 14px; height: 14px;
  border-radius: 999px;
  border: 2px solid rgba(255,255,255,.25);
  border-top-color: rgba(255,255,255,.85);
  display:inline-block;
  animation: spin .8s linear infinite;
}

/* footer */
.foot{
  padding: 10px 12px 12px;
  font-size: 12px;
  border-top: 1px solid rgba(255,255,255,.06);
  background: rgba(0,0,0,.10);
}

@media (max-width: 960px){
  .chatAdmin{
    height: auto;
    min-height: calc(100vh - 40px);
    overflow: visible;
  }

  .grid{
    grid-template-columns: 1fr;
    overflow: visible;
  }

  .left,
  .right{
    height: auto;
    min-height: 0;
  }

  .list{
    max-height: 42vh;
  }

  .msgs{
    max-height: 52vh;
  }
}

@media (max-width: 980px){
  .grid{ grid-template-columns: 1fr; }
}
</style>
