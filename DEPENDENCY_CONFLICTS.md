# DEPENDENCY CONFLICT REPORT

**Generated:** 2026-05-20  
**Comparison:** Project 2 (Main) vs Project 1 (New UI - old-project1)

---

## SUMMARY

**Status:** ✅ Mostly Compatible (1 Critical Conflict)

**Critical Issues:** 1  
**Warnings:** 2  
**Safe to Merge:** All other dependencies

---

## CRITICAL CONFLICTS

### 🔴 #1: Tailwind CSS Major Version Mismatch

| Package | Project 2 Version | Project 1 Version | Status |
|---------|------------------|-------------------|--------|
| `tailwindcss` | 3.3.0 | 4.0 | 🔴 **BREAKING** |
| `@tailwindcss/postcss` | Not installed | ^4 | 🔴 **NEW DEP** |

**Impact:** BLOCKS MIGRATION

**Resolution Required:**
```bash
# Option A: Downgrade Project 1 to Tailwind v3 (RECOMMENDED)
# - Rewrite old-project1 CSS to v3 syntax
# - Use Project 2's tailwind.config.ts as base
# - Effort: 2-3 hours

# Option B: Upgrade Project 2 to Tailwind v4 (HIGH RISK)
# - Rewrite all existing CSS to v4 syntax
# - Risk breaking admin/blog/CMS UI
# - Effort: 8-12 hours
# - NOT RECOMMENDED
```

**Action:** Choose Option A - downgrade Project 1 components to Tailwind v3

---

## FINAL MERGED package.json RECOMMENDATIONS

### Production Dependencies

**Keep ALL Project 2 dependencies** (no removals)

**Potentially ADD from Project 1:**
```json
{
  "@gsap/react": "^2.1.2"  // Only if needed for GSAP components
}
```

### Dev Dependencies

**Keep ALL Project 2 dev dependencies**

**DO NOT ADD from Project 1:**
- ❌ `@tailwindcss/postcss` (Tailwind v4 only)
- ❌ `tailwindcss@^4` (using v3 instead)

---

## INSTALLATION COMMANDS

After merging package.json:

```bash
# 1. Lock Tailwind to v3
npm install tailwindcss@3.3.0 --save-exact

# 2. Install any new dependencies (if @gsap/react is needed)
npm install @gsap/react

# 3. Clean install to resolve any conflicts
rm -rf node_modules package-lock.json
npm install

# 4. Verify no peer dependency warnings
npm list
```

---

## ESTIMATED IMPACT

**Risk Level:** 🟡 MEDIUM (manageable with careful execution)

**Time to Resolve Conflicts:** 2-3 hours (mostly Tailwind CSS downgrade)

**Blocker:** Tailwind v3/v4 incompatibility - must be resolved before any UI merge

**Recommendation:** Proceed with Option A (downgrade Project 1 to Tailwind v3)
