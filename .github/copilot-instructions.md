# Exsel Frontend - AI Copilot Instructions

## Project Overview
**Exsel** is a vehicle no-entry zone detection and automated challan (traffic fine) system. It uses computer vision (OpenCV, TensorFlow) and OCR (Tesseract) to detect vehicles violating no-entry zones, extract license plates, and issue digital challans through a dual-role web interface.

## Architecture & Data Flow

### Core Components
1. **Authentication & Authorization** (`AuthContext.tsx`)
   - Firebase Auth handles user login/logout
   - Firestore stores user role (admin/user)
   - Role verification occurs both during login and per-request to prevent escalation

2. **Dual Dashboard System** (Admin vs User)
   - **Admin**: VehicleDetection, AdminDashboard, AdminChallanHistory
   - **User**: UserDashboard, ChallanPayment, ChallanHistory
   - Routes in `App.tsx` default to `/admin/dashboard`; no ProtectedRoute wrapper currently used (TODO: implement)

3. **Computer Vision Pipeline** (`utils/vehicleDetection.ts`, `utils/numberPlateDetection.ts`)
   - OpenCV.js: Detects vehicles in images/video streams (grayscale, Gaussian blur, Canny edges)
   - Tesseract.js: Extracts license plate text via OCR (regex: `[A-Z]{2}\s*\d{2}\s*[A-Z]{2}\s*\d{4}`)
   - Camera calibration: Calculates vehicle dimensions using focal length and sensor width

4. **Challan Management** (`utils/challanUtils.ts`, `challanData.json`)
   - Static violation types (speeding, redLight, noHelmet, etc.) with predefined fine amounts
   - Firestore collections: `challans` (per-user, per-admin), `users` (stores role)
   - Status flow: `pending` → `paid` (with paidAt timestamp)

5. **Backend Services**
   - Firebase: Authentication, Firestore (document DB), Storage (image uploads)
   - Config in `.env.local` (user must provide API keys)

### Data Models
```typescript
// Challan document structure
{
  id: string;
  vehicleNumber: string;
  location: string;
  timestamp: Firestore.Timestamp;
  amount: number;
  status: "pending" | "paid";
  vehicleType: string;  // motorcycle, car, truck, auto
  violationType: string; // speeding, redLight, noHelmet, etc.
  userId: string;
  paidAt?: Timestamp;
  paymentMethod?: "card" | "wallet";
}
```

## Development Workflow

### Setup
```bash
npm install
# Create .env.local with Firebase credentials (apiKey, projectId, storageBucket, etc.)
npm run dev      # Vite dev server on http://localhost:5173
npm run build    # Production build
npm run lint     # ESLint check
```

### Key Dependencies
- **React Router v6**: Client-side routing (Routes, Navigate, useParams)
- **Vite**: Build tool with HMR support
- **Tailwind CSS**: Utility-first styling (see `tailwind.config.js`)
- **Firebase SDK**: Auth, Firestore, Storage
- **Computer Vision**: OpenCV.js, TensorFlow.js, Tesseract.js
- **UI Components**: Lucide React icons, Chart.js/Recharts for dashboards

### Common Commands Not in package.json
- `vite preview`: Serve production build locally
- Manual Vite config debugging: Edit `vite.config.ts` to add plugins (e.g., compression, aliases)

## Project-Specific Patterns & Conventions

### 1. Firebase Context Pattern
- Use `useAuth()` hook anywhere in component tree (AuthProvider wraps App)
- Auth state includes `currentUser`, `userRole`, and `loading` flag
- Always check `loading === true` before rendering to avoid auth races

### 2. Async Firestore Queries
- All Firestore operations use promise-based API (not real-time listeners in most cases)
- User challans ordered by `timestamp` descending; use `orderBy()` before `getDocs()`
- Error handling: Catch and console.error; no toast/notification pattern currently implemented

### 3. Number Plate Detection
- Regex validation: `[A-Z]{2}\s*\d{2}\s*[A-Z]{2}\s*\d{4}` (Indian plate format)
- Tesseract worker is initialized once and reused (stateful, don't recreate per frame)
- Image preprocessing: Grayscale + Gaussian blur + Canny edges before OCR

### 4. Challan Amount Calculation
- Base amount from `challanData.json` violation type
- Vehicle type modifiers exist but not fully integrated (see `vehicleTypes` object)
- Add location-based multipliers or time-of-day adjustments in `challanUtils.ts`

### 5. File Organization
- Utilities separate by concern: `challanUtils.ts`, `vehicleDetection.ts`, `numberPlateDetection.ts`
- Static data in `src/data/` (challanData.json, vehicleData.json)
- Page components in `pages/` split by role (user/, admin/)

## Integration Points & Dependencies

### Firebase Firestore Collections
- **users**: `{ uid, email, role, createdAt }`
- **challans**: User-facing, linked by userId; admin queries all via root query

### External APIs/Libraries
- OpenCV.js: Loaded via CDN; check for `window.cv` before use
- Tesseract.js: Web worker (threaded); memory overhead on large batch operations
- Lucide React: Icon library with tree-shaking support

### Cross-Component Communication
- ProtectedRoute component exists but is not enforced (TODO: use in routing)
- No state management library (Redux/Zustand); AuthContext only global state
- Video/webcam refs managed locally in VehicleDetection.tsx; no reusable hook yet

## Common Gotchas & TODOs

1. **Missing .env.local**: App will fail silently; Firebase config errors appear in console only
2. **ProtectedRoute unused**: Routes are accessible without role validation (security gap)
3. **No real-time updates**: Dashboards don't reflect new challans until manual refresh
4. **OCR accuracy**: Tesseract struggles with low-res plate images; preprocessing critical
5. **Memory leaks**: Webcam and OpenCV Mats must be cleaned up in `useEffect` cleanup
6. **No pagination**: ChallanHistory loads all records; query limits needed for scale
7. **Error UI**: No toast notifications; errors logged to console only

## When Adding Features

- **New violation types**: Add to `src/data/challanData.json` and update `ViolationType` type
- **New pages**: Create in `pages/[role]/` and add Route in `App.tsx`
- **Firestore schema changes**: Update TypeScript interfaces in `challanUtils.ts` and handle backward compat
- **Computer vision improvements**: Test OpenCV operations in browser DevTools with `window.cv` inspector
- **Payment integration**: Hook into ChallanPayment.tsx status update flow; emit challan ID to backend

## Styling & Build Notes

- Tailwind CSS configured in `tailwind.config.js`; PostCSS pipeline active
- ESLint uses `@eslint/js` + TypeScript; run `npm run lint` before commits
- Vite excludes `lucide-react` from auto optimization (manually configured in `vite.config.ts`)
- Production build optimizes tree-shaking; monitor bundle size with `vite build --analyze` (requires plugin)
