# RideBuddy – MVP v0.2  
## Product Requirements Document (With Clarifications)

---

# 1. Project Objective

Build a cross-platform mobile application (Android + iOS) that allows 2–5 users to:

1. Authenticate using phone OTP  
2. Create or join a ride group (riding session)  
3. Set a shared destination (leader only)  
4. Share live GPS location (foreground only)  
5. View all group members and the shared destination on a map in near real time  
6. Optionally open Google Maps / Apple Maps for turn-by-turn navigation to the shared destination

This is a working prototype / MVP, but should be production-ready in terms of flow, error handling, and basic security.

Not included:

- Monetization  
- Scaling / multi-region architecture  
- Background location tracking (no continuous tracking while app is fully backgrounded)  
- Route planning APIs or drawing routes inside RideBuddy  
- Voice / chat communication  
- Push notifications  
- Advanced analytics or A/B testing  
- Complex profile system or social graph  

---

# 2. Technology Stack (Mandatory)

The project must use:

- **React Native (Expo managed workflow)**  
- **Firebase Authentication (Phone OTP)**  
- **Firebase Firestore**  
- **react-native-maps**  
- **expo-location**

Constraints:

- No custom backend server  
- No additional third-party cloud services (beyond Firebase, Expo, and libraries listed above)  
- No Redux or heavy external state management  
- No WebRTC  
- No push notifications  
- No server-based route planning (e.g., Google Directions API)  

Target platforms:

- Android: **API level 28+ (Android 9+)**  
- iOS: **iOS 13+**  

Devices:

- Phones only  
- Both **portrait** and **landscape** orientations supported  

---

# 3. Functional Modules

---

## MODULE 1 — Authentication

### Requirements

- Phone number input (India focus, but no strict E.164 enforcement in UI)  
- OTP verification via Firebase Authentication (Phone)  
- On successful login:
  - Create `users` document if it does not exist
  - Manage **single active session per user**:
    - New login **kicks out** any previous device

### Behavior

1. User opens app → Splash Screen → Login Screen  
2. Enter phone number → request OTP  
3. Enter OTP → verify via Firebase  
4. On success:
   - If `users/{uid}` does not exist → create it  
   - Set `activeSessionId` (random token) for this login  
   - Listen to own `users/{uid}`; if `activeSessionId` changes to another value → logout this device and show message:  
     - “You’ve been logged out because your account was used on another device.”

### Firestore Structure

Collection: `users`  
Document ID: `userId` (Firebase Auth `uid`)

Fields:

- `userId` (string)  
- `phoneNumber` (string)  
- `createdAt` (timestamp)  
- `language` (string, optional, e.g. `"en-IN"`)  
- `activeSessionId` (string; identifies current login session, used to kick old device)  
- `displayName` (string, optional; last used nickname for rides)

### Success Criteria

- User can log in successfully on Android and iOS.  
- User document exists in Firestore after login.  
- Only **one device** remains logged in per user; older sessions are logged out.

---

## MODULE 2 — Group (Riding Session) Management

A “group” is a **riding session**, similar to a Zoom/Meet link:

- Max **5 members** per group.  
- Each user can be in **only one active group at a time**.  
- Group is **auto-deleted** when it has **no members**.  

### 2.1 Create Group (Create Session)

#### Behavior

- From Home Screen, user taps **Create Group**.  
- User sets:
  - A **destination** (via simple UI: pick on map or enter coordinates/address – MVP can use map tap or basic input)
  - Optional friendly name for the destination (`destinationName`)  
- App generates unique `groupId` (6–8 character random string).  
- Create document in `groups`.  
- Add creator to `groupMembers`.  
- Set creator as `leaderId`.  
- Enforce:
  - User is not already in another active group.
  - User has not exceeded **2 groups created per hour** (client-side enforced).

#### Firestore

Collection: `groups`  
Document ID: `groupId`

Fields:

- `groupId` (string)  
- `leaderId` (string; `userId`)  
- `createdAt` (timestamp)  
- `destinationLat` (number; required)  
- `destinationLng` (number; required)  
- `destinationName` (string, optional; simple label entered by leader)

Collection: `groupMembers` (flat collection, not subcollection)

Fields:

- `groupId` (string)  
- `userId` (string)  
- `joinedAt` (timestamp)

> Note: Business rules (max 5 members, 1 active group per user, auto-delete when empty) are enforced in client logic; there is no custom backend.

---

### 2.2 Join Group

#### Behavior

- From Home Screen, user manually enters `groupId` (code) and taps **Join Group**.  
- Validate:
  - Group exists.  
  - Current member count for this `groupId` < 5.  
  - User is **not already in another active group**.  
- Prompt for **display name (nickname)**:
  - Required, non-empty
  - Max length: **20 characters**
  - Pre-filled with `users.displayName` if present, editable
- On success:
  - Add `{ groupId, userId, joinedAt }` to `groupMembers`.  
  - Update `users.displayName` with chosen nickname.  

#### Failure Conditions

- Invalid `groupId` → show toast: e.g., “Group not found. Check the code and try again.”  
- Group full → show toast: “This group is full (max 5 members).”  
- User already in another active group → show toast: “You are already in another active ride. Leave it before joining a new one.”  

---

### 2.3 Group Lifecycle & Leadership

#### Rules

- **Leader**:
  - The creator is initially `leaderId`.  
  - Leader can **end the ride** (close group).  

- **Leadership transfer**:
  - If leader leaves while other members remain:
    - Leadership transfers automatically to the **member who joined next (earliest `joinedAt` after leader)**.
    - Update `groups.leaderId` accordingly.  

- **Group deletion**:
  - If the last member leaves:
    - **Delete** the group and associated `groupMembers` entries (client-side cleanup).  

- **Rejoin**:
  - If a user leaves a still-active group:
    - They can rejoin later using the same `groupId` (if capacity allows).  
  - If leader ends the group and all members leave:
    - Group is deleted; rejoining requires a **new** group creation.

- **Rate Limiting (Create Group)**:
  - A user can create at most **2 groups per hour**.
  - Implemented client-side using:
    - Timestamps of groups created by this user (queried from `groups`).  
  - Hard enforcement at Firestore rules level is minimal due to lack of backend.

---

## MODULE 3 — Location Sharing

### Permissions

- Request **foreground location permission only** (`expo-location`).  
- Do **NOT** implement background tracking or background tasks for location in MVP.  

### Behavior

When user navigates to the **Ride Screen** (for a specific group):

1. Check location permission:
   - If not granted:
     - Show a clear explanation:  
       - “RideBuddy needs your location to share it with your group.”  
     - Prompt for permission.
   - If permanently denied:
     - Show message and button to open OS Settings.  

2. When permission is granted and Ride Screen is **in foreground**:
   - Start polling location every **3 seconds**:
     - Fetch `latitude`, `longitude`, `timestamp`.
     - Use **balanced accuracy** (not maximum precision) to balance battery and accuracy.  

3. For each poll:
   - Overwrite Firestore document in `liveLocations/{userId}`:

Collection: `liveLocations`  
Document ID: `userId`

Fields:

- `userId` (string; `uid`)  
- `groupId` (string; current group)  
- `lat` (number)  
- `lng` (number)  
- `timestamp` (timestamp; last update time)

### Foreground / Background Rules

- While Ride Screen is **foreground**:
  - Poll and write location every 3 seconds.  

- When app goes to **background** (or user navigates away from Ride Screen to Home or other screen):
  - **Stop** polling and writing location.  
  - On returning to Ride Screen:
    - Restart polling and Firestore updates.
    - Show a brief toast:  
      - “Location sharing was paused while the app was in background. Sharing resumed.”  

### GPS Temporarily Unavailable

- If location cannot be refreshed (e.g., weak GPS):
  - Keep **last known location** for that user.  
  - Optionally show a subtle toast: “GPS signal weak; showing last known location.”  
  - Do not overwrite Firestore with `null`.  

---

## MODULE 4 — Live Map Rendering

### Behavior

On **Ride Screen**:

1. Determine the current user’s active `groupId` (from navigation params or state).  
2. Subscribe to Firestore:
   - `liveLocations` where `groupId == currentGroupId`.  
3. Subscribe or fetch:
   - `groups/{groupId}` to get destination (and leader info if needed).  
   - `groupMembers` for that `groupId` to know who is in the group.  
4. Render:
   - A map (using `react-native-maps`).  
   - A marker for each group member.
   - A marker for the **destination**.

### Map Requirements

- Use `react-native-maps`.  
- Initial behavior:
  - Start with a **default region** while fetching the user’s first location.  
  - After first valid location:
    - Center map on current user.  
- Current user marker:
  - Color: blue.  
- Other users:
  - Color: red.  
- Destination:
  - Another distinct marker (e.g., custom color or icon).  

Other requirements:

- No clustering.  
- No polyline.  
- No in-app route drawing between user and destination or between members.  
- Free panning and zooming:
  - User can move the map freely.
- A **“Re-center”** button:
  - Re-center map on the current user’s location.  

### Stale Location Handling

- If a user’s `timestamp` in `liveLocations` is **older than 30 seconds**:
  - Their marker is shown in **grey** (stale).  
  - Marker callout or label should show “Last updated X seconds ago” (approximate).  

### Display Names

- Marker labels:
  - Use the **nickname** (`displayName`) provided on join.  
  - Never display raw phone numbers.  

---

## MODULE 5 — Navigation to Destination (External Maps)

### Behavior

- On Ride Screen, show basic info about the **destination** (e.g., name or “Destination”).  
- Provide a button: **“Navigate in Maps”** (exact label can be adjusted).  
- On tap:
  - Use platform-appropriate deep links to open:
    - Google Maps or default maps app with the **destination coordinates** for driving directions.  
  - Examples (implementation detail):
    - iOS / Apple Maps: `http://maps.apple.com/?daddr=lat,lng`  
    - Google Maps (if available): `comgooglemaps://?daddr=lat,lng&directionsmode=driving`  

Constraints:

- Do not draw routes inside RideBuddy.  
- Do not call Google Directions API or similar from within the app.  
- Rely on external apps for actual turn-by-turn navigation.

---

# 6. Screens

1. **Splash Screen**
   - Brief app name/logo view.
   - Checks auth state (logged in or not).
   - Navigates to Login or Home accordingly.

2. **Intro / Onboarding Screen (simple)**
   - One simple screen (optional but recommended) explaining:
     - What RideBuddy does (share live ride locations in a small group).
     - That it needs location and phone auth.
   - Can be skippable / shown only on first launch.

3. **Login Screen**
   - Phone number input.
   - OTP request and verification flow.
   - Toast-style errors for:
     - Invalid OTP.
     - Network failures.
   - After 3 failed OTP attempts:
     - Block further attempts for **2 hours** (local client logic).
     - Show toast with message about cooldown.

4. **Home Screen**
   - Shows:
     - “Create Group” button.
     - “Join Group” input (for `groupId`) + “Join” button.
   - If user is already in an active group:
     - Either:
       - Show an option to “Rejoin Ride” / navigate directly to Ride Screen.
       - Prevent creating/joining another group until they leave/end the current one.
   - Should display minimal info: current groupId and role (leader or member) if in a group.

5. **Join Group Flow (UI)**
   - After entering a valid `groupId`:
     - Show a dialog/screen to:
       - Confirm `groupId`.
       - Input **display name** (required, prefilled with last `displayName` if available, max 20 chars).
   - Show proper error toasts for:
       - Invalid group.
       - Group full.
       - Already in another group.

6. **Ride Screen**
   - Map view (live updating).  
   - Shows:
     - All riders as markers with their nicknames.
     - Destination marker.
   - Controls:
     - **Exit / Leave** button:
       - If user is **leader**:
         - Option to **End Ride** (close group for everyone) or Leave?
           - MVP: ending ride means leader leaves; if no other members → delete group; if others remain → transfer leadership automatically.
       - If user is **member**:
         - Leave group; remove them from `groupMembers`; their location updates stop.
     - **Re-center** button.
     - **Navigate in Maps** button (opens external maps app with destination).
   - Error/info toasts for:
     - Location permission denied.
     - Offline status.
     - GPS weak (optional).

---

# 7. Folder Structure (Mandatory)

/src  
  /screens  
    SplashScreen.js  
    IntroScreen.js  
    LoginScreen.js  
    HomeScreen.js  
    RideScreen.js  

  /services  
    firebaseConfig.js  
    authService.js  
    groupService.js  
    locationService.js  

  /hooks  
    useLiveLocation.js  

Rules:

- All **Firebase logic** inside `/services` (auth, groups, membership, location writes).  
- UI components (screens) must **not** call Firebase directly.  
- Hooks like `useLiveLocation` may call functions from `/services`.  

---

# 8. State Management

Use:

- React hooks (`useState`, `useEffect`)  
- Minimal `useRef` and `useMemo` as needed  

Do **NOT** use:

- Redux  
- MobX  
- Heavy Context API (only minimal context if absolutely necessary, e.g., for auth state)

Keep it simple and local to screens/hooks.

---

# 9. Error Handling

Must handle and show user-friendly **toast-style** messages (non-blocking where possible) for:

- **Location permission denied**:
  - Initial deny: explain why needed and prompt again.  
  - Permanent deny: show “Open Settings” action.  

- **OTP failure**:
  - Basic errors (wrong OTP, network failure).
  - After 3 failed attempts → local 2-hour cooldown; show toast explaining the wait.

- **Invalid group ID**:
  - “Group not found. Check the code and try again.”

- **Group full (5 members)**:
  - “This group is full (max 5 members).”

- **Firestore write failure**:
  - “Could not save your data. Please try again.”

- **Network error / offline**:
  - Show a one-time offline indication.
  - Provide **Refresh** button to recheck connection when user wants.

- **Session kicked (multi-device login)**:
  - On detecting `activeSessionId` mismatch:
    - Logout and show message: “You’ve been logged out because your account was used on another device.”

---

# 10. Performance Requirements

- Location update interval: **3 seconds**.  
- Firestore write: every 3 seconds while Ride Screen is in foreground and permission is granted.  
- Snapshot listeners:
  - Must **unsubscribe** on screen exit or component unmount to avoid memory leaks and unnecessary reads.  

Responsiveness:

- Location changes on one device should be visible on others in the same group **within 5 seconds** under normal network conditions.  

---

# 11. Definition of Done

The app is complete when:

1. Installed on at least one Android phone and one iPhone.  
2. Both users log in successfully using phone OTP.  
3. One user creates a group with a destination.  
4. The other user joins the group with a nickname.  
5. When one device moves:
   - The other sees that user’s marker update on the map within **5 seconds**.  
6. Destination is visible to all members and:
   - Tapping “Navigate in Maps” opens an external maps app with correct destination.  
7. No crashes during **10-minute manual ride test**, including:
   - Attempting to join a **full (5-member)** group.  
   - Network drop mid-ride (offline state handled gracefully).  
   - Switching between screens (Home ↔ Ride ↔ Login as needed).  
   - All members can see each other’s locations.  
8. Group lifecycle behaviors:
   - Auto-delete when last member leaves.  
   - Leadership transfers when leader leaves but others remain.  

---

# 12. Explicit Non-Goals

The coding agent must **NOT**:

- Add route planning APIs or draw polylines/turn-by-turn routes inside RideBuddy.  
- Add background location tracking beyond the chosen MVP behavior.  
- Add analytics platforms or complex logging (only minimal logs if needed).  
- Add push notifications.  
- Add animations beyond default transitions.  
- Add monetization (ads, IAP, subscriptions, etc.).  
- Add custom backend server or Cloud Functions logic beyond Firestore security rules.  
- Add social features (friends, chat, social graph).  
- Add complex legal/privacy policy screens (we may add a placeholder later).  

---

# 13. Development Order (Mandatory)

Build in this order:

1. Firebase configuration (`firebaseConfig.js`)  
2. Authentication (`authService`, LoginScreen, basic Splash)  
3. Group creation / join (`groupService`, HomeScreen)  
4. Basic Ride Screen layout (static map + simple controls)  
5. Location polling (`locationService`, `useLiveLocation`)  
6. Firestore sync for `liveLocations`  
7. Map rendering with group members + destination  
8. Error handling / toasts and edge cases (offline, group full, invalid OTP, etc.)  

---

# 14. Deliverables

- Fully runnable **Expo** project (managed workflow).  
- Clean, modular structure as defined in `/src`.  
- No `TODO` comments; all referenced functionality implemented.  
- All imports resolved and code builds successfully.  
- App runs on physical Android and iOS devices via Expo or standalone builds.  

This is the updated PRD reflecting all clarifications and constraints for a production-ready MVP of **RideBuddy**.
