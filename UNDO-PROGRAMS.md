# UNDO: Hide Programs from Teachers and Students

This document explains how to **undo** the changes that hide the Programs feature from Teachers and Students.

## What Was Changed

**Date**: December 27, 2024
**Scope**: Frontend UI only - Backend remains unchanged

**Summary**: The Programs sidebar link was hidden from Teachers (Moderators), Course Creators (Instructors), and Students. It now only appears for System Managers (admins).

---

## Changes Made

### File Modified: `/frontend/src/utils/index.js`

**Location**: Lines 473-483 (Programs sidebar item)

**Original Code** (BEFORE hiding):
```javascript
{
	label: 'Programs',
	icon: 'Route',
	to: 'Programs',
	activeFor: ['Programs', 'ProgramDetail'],
	await: true,
	condition: () => {
		return checkIfCanAddProgram()
	},
},
```

**Modified Code** (AFTER hiding):
```javascript
{
	label: 'Programs',
	icon: 'Route',
	to: 'Programs',
	activeFor: ['Programs', 'ProgramDetail'],
	await: true,
	condition: () => {
		// Only show Programs to System Managers (admins)
		return isAdmin()
	},
},
```

**What Changed**:
- Function call changed from `checkIfCanAddProgram()` to `isAdmin()`
- Added comment explaining admin-only visibility

---

## How to UNDO (Restore Programs for All Users)

### Option 1: Manual Edit (Recommended)

1. Open the file:
   ```bash
   nano /Users/raibasharatali/Desktop/lms/frontend/src/utils/index.js
   ```
   Or use your preferred editor.

2. Find the Programs sidebar item (around line 473-483)

3. Replace this:
   ```javascript
   condition: () => {
       // Only show Programs to System Managers (admins)
       return isAdmin()
   },
   ```

4. With the original code:
   ```javascript
   condition: () => {
       return checkIfCanAddProgram()
   },
   ```

5. Save the file

6. Rebuild the frontend:
   ```bash
   cd frontend
   yarn build
   ```

7. Clear cache:
   ```bash
   bench --site yoursite.test clear-cache
   ```

8. Refresh your browser (hard refresh: Ctrl+Shift+R or Cmd+Shift+R)

---

### Option 2: Git Revert (If committed)

If you committed this change to git:

```bash
# Find the commit hash
git log --oneline | grep -i "program"

# Revert the specific commit
git revert <commit-hash>

# Or reset to before the change (CAUTION: loses all uncommitted work)
git reset --hard HEAD~1
```

Then rebuild:
```bash
cd frontend
yarn build
bench --site yoursite.test clear-cache
```

---

## Understanding the Original Logic

The `checkIfCanAddProgram()` function (located at line 573-583 in `index.js`) shows Programs when:

1. **User is a Moderator (Teacher)** - Always shows
2. **User is an Instructor (Course Creator)** - Always shows
3. **User is a Student** - Shows if they have:
   - Enrolled programs (`programs.data?.enrolled.length > 0`)
   - OR published programs available (`programs.data?.published.length > 0`)

**Original Function** (unchanged in this modification):
```javascript
const checkIfCanAddProgram = () => {
	const { userResource } = usersStore()
	const { programs } = useSettings()
	if (!userResource.data) return false
	if (userResource?.data?.is_moderator || userResource?.data?.is_instructor) {
		return true
	}
	return (
		programs.data?.enrolled.length > 0 ||
		programs.data?.published.length > 0
	)
}
```

The `isAdmin()` function (line 564-571) only returns true for System Managers:
```javascript
const isAdmin = () => {
	const { userResource } = usersStore()
	if (!userResource.data) return false
	if (userResource?.data?.is_system_manager) {
		return true
	}
	return false
}
```

---

## What Was NOT Changed

- **Routes**: All Program routes in `/frontend/src/router.js` remain accessible
  - `/programs` - Programs list page
  - `/programs/:programName` - Program detail page
  - Admins, Teachers, and Students can still access via direct URL

- **Backend**: All backend APIs in `/lms/lms/api.py` remain functional
  - Program creation, editing, enrollment still work
  - Database queries unchanged

- **Pages**: Program page components unchanged
  - `/frontend/src/pages/Programs/Programs.vue`
  - `/frontend/src/pages/Programs/ProgramDetail.vue`
  - `/frontend/src/pages/Programs/StudentPrograms.vue`
  - Role-based views still work on these pages

- **Permissions**: Frappe DocType permissions for `LMS Program` unchanged
  - Teachers can still create/edit programs (if they navigate to the URL)
  - Students can still enroll in programs

---

## Impact Summary

**Visible Changes**:
- ✅ Programs link hidden from sidebar for Teachers
- ✅ Programs link hidden from sidebar for Course Creators
- ✅ Programs link hidden from sidebar for Students
- ✅ Programs link visible ONLY in admin sidebar

**Still Works**:
- ✅ Direct URL access to `/lms/programs` (all roles)
- ✅ Backend APIs for program management
- ✅ Program enrollment and functionality
- ✅ Program-related database operations

**Result**: This is a **UI-only change**. The feature is hidden from navigation but fully functional via direct URLs.

---

## Testing After UNDO

After restoring the original code:

1. **Login as Teacher (Moderator)**:
   - Programs should appear in sidebar

2. **Login as Instructor (Course Creator)**:
   - Programs should appear in sidebar

3. **Login as Student**:
   - Programs should appear if they have enrolled or published programs
   - Won't appear if they have no programs

4. **Login as System Manager**:
   - Programs should appear in sidebar (same as before)

---

## Alternative: Show Programs to Specific Roles

If you want to show Programs to some roles but not others, modify the condition:

### Example: Show to Admins and Teachers only
```javascript
condition: () => {
	const { userResource } = usersStore()
	if (!userResource.data) return false
	return userResource.data.is_system_manager || userResource.data.is_moderator
},
```

### Example: Show to Admins and Instructors only
```javascript
condition: () => {
	const { userResource } = usersStore()
	if (!userResource.data) return false
	return userResource.data.is_system_manager || userResource.data.is_instructor
},
```

### Example: Hide from Students only
```javascript
condition: () => {
	const { userResource } = usersStore()
	if (!userResource.data) return false
	// Show to everyone except regular students
	return (
		userResource.data.is_system_manager ||
		userResource.data.is_moderator ||
		userResource.data.is_instructor ||
		userResource.data.is_evaluator
	)
},
```

---

## Support

If you encounter issues after undoing:

1. **Clear browser cache**: Hard refresh (Ctrl+Shift+R)
2. **Clear Frappe cache**: `bench --site yoursite.test clear-cache`
3. **Rebuild frontend**: `cd frontend && yarn build`
4. **Check browser console**: F12 → Console for JavaScript errors
5. **Check file syntax**: Ensure no missing commas or brackets

---

## Related Files (Reference Only - Not Modified)

- `/frontend/src/pages/Programs/Programs.vue` - Main programs page
- `/frontend/src/pages/Programs/StudentPrograms.vue` - Student program view
- `/frontend/src/pages/Programs/ProgramDetail.vue` - Program detail page
- `/frontend/src/router.js` - Route definitions (lines 191-199)
- `/lms/lms/api.py` - Backend API endpoints
- `/lms/lms/doctype/lms_program/` - Program DocType

---

*Document Created: December 27, 2024*
*Change Type: Frontend UI Only*
*Reversibility: 100% - Simple code replacement*
