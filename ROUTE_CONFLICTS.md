# ROUTE COLLISION & MERGE ANALYSIS

**Generated:** 2026-05-20

---

## ROUTE COMPARISON MATRIX

| Route | Project 2 (Main) | Project 1 (New UI) | Status | Action |
|-------|-----------------|-------------------|--------|--------|
| `/` | ✅ Homepage | ✅ Homepage | 🟡 COLLISION | **REPLACE** with P1 |
| `/about` | ✅ About page | ✅ About page | 🟡 COLLISION | **REPLACE** with P1 |
| `/services` | ✅ Services index | ✅ Services page | 🟡 COLLISION | **REPLACE** with P1 |
| `/services/tracking-architecture` | ✅ Detail page | ❌ N/A | ✅ UNIQUE | **KEEP** P2 |
| `/industries` | ✅ Industries | ✅ Industries | 🟡 COLLISION | **REPLACE** with P1 |
| `/blog` | ✅ Blog list (DB) | ✅ Blog list (UI) | 🟠 COMPLEX | **MERGE** UI |
| `/blog/[slug]` | ✅ Blog post (DB) | ✅ Blog post (UI) | 🟠 COMPLEX | **MERGE** UI |
| `/case-studies` | ✅ List (DB) | ✅ List (UI) | 🟠 COMPLEX | **MERGE** UI |
| `/case-studies/[slug]` | ✅ Detail (DB) | ✅ Detail (UI) | 🟠 COMPLEX | **MERGE** UI |
| `/portfolio` | ✅ Portfolio grid | ❌ N/A | ✅ UNIQUE | **KEEP** P2 |
| `/contact` | ❌ N/A | ✅ Contact form | ✅ NEW | **ADD** from P1 |
| `/audit` | ❌ N/A | ✅ Audit request | ✅ NEW | **ADD** from P1 |
| `/admin/*` | ✅ Admin CMS (12+ routes) | ❌ N/A | ✅ UNIQUE | **KEEP** P2 |
| `/login` | ✅ Login | ❌ N/A | ✅ UNIQUE | **KEEP** P2 |

---

## COLLISION TYPES

### 🟢 Type 1: SIMPLE REPLACE (Low Risk)

**Routes:**
- `/` (homepage)
- `/about`
- `/services` (index only)
- `/industries`

**Strategy:**
1. Copy Project 1's page file
2. Copy associated components/sections
3. Update imports and paths
4. Test responsive design

**Estimated time:** 3-4 hours total

---

### 🟡 Type 2: UI MERGE (Medium Risk)

**Routes:**
- `/blog` → Blog list
- `/blog/[slug]` → Individual blog posts
- `/case-studies` → Case studies list
- `/case-studies/[slug]` → Individual case studies

**Strategy:**
1. **DO NOT replace** Project 2's page files
2. Extract UI components from Project 1
3. Apply Project 1's styling to Project 2's components
4. Keep ALL data fetching logic from Project 2
5. Test with real database data

**Estimated time:** 4-6 hours

---

## ROUTE COLLISION SUMMARY

| Collision Type | Count | Risk Level | Estimated Time |
|----------------|-------|------------|----------------|
| Simple Replace | 4 | 🟢 LOW | 3-4 hours |
| UI Merge | 4 | 🟡 MEDIUM | 4-6 hours |
| New Routes | 4 | 🟢 LOW | 2-3 hours |
| Keep As-Is | 20+ | ✅ NONE | 0 hours |

**Total Estimated Time:** 9-13 hours

**Critical Path:**
1. Simple replaces first (quick wins)
2. New routes second (isolated, low risk)
3. UI merges last (complex, requires careful testing)
