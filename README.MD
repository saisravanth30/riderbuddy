# RideSync – MVP v0.1
## Product Requirements Document (For Coding Agent)

---

# 1. Project Objective

Build a cross-platform mobile application (Android + iOS) that allows 2–5 users to:

1. Authenticate using phone OTP
2. Create or join a ride group
3. Share live GPS location (foreground only)
4. View all group members on a map in near real-time

This is a working prototype.

Not included:
- Monetization
- Scaling
- Background tracking
- Route planning
- Voice communication
- Push notifications

---

# 2. Technology Stack (Mandatory)

The project must use:

- React Native (Expo managed workflow)
- Firebase Authentication (Phone OTP)
- Firebase Firestore
- react-native-maps
- expo-location

Constraints:
- No custom backend server
- No additional third-party services
- No Redux or external state management
- No WebRTC
- No push notifications

---

# 3. Functional Modules

---

## MODULE 1 — Authentication

### Requirements

- Phone number input
- OTP verification via Firebase
- On successful login:
  - Create user document if not exists

### Firestore Structure

Collection: `users`  
Document ID: `userId`

Fields:
- userId (string)
- phoneNumber (string)
- createdAt (timestamp)

### Success Criteria

- User can log in successfully on Android and iOS.
- User document exists in Firestore after login.

---

## MODULE 2 — Group Management

### Create Group

Behavior:
- Generate unique `groupId` (6–8 character random string).
- Create document in `groups`.
- Add creator to `groupMembers`.

Firestore:

Collection: `groups`  
Document ID: `groupId`

Fields:
- groupId (string)
- leaderId (string)
- createdAt (timestamp)

Collection: `groupMembers`

Fields:
- groupId (string)
- userId (string)
- joinedAt (timestamp)

---

### Join Group

Behavior:
- User manually enters `groupId`.
- Validate:
  - Group exists.
  - Member count < 5.
- Add user to `groupMembers`.

Failure Conditions:
- Invalid groupId → show error.
- Group full → show error.

---

## MODULE 3 — Location Sharing

### Permissions

- Request foreground location permission only.
- Do NOT implement background tracking.

### Behavior

When user enters Ride Screen:

1. Start polling location every 3 seconds.
2. Fetch:
   - latitude
   - longitude
   - timestamp
3. Update Firestore document (overwrite).

Firestore:

Collection: `liveLocations`  
Document ID: `userId`

Fields:
- userId (string)
- groupId (string)
- lat (number)
- lng (number)
- timestamp (timestamp)

---

## MODULE 4 — Live Map Rendering

### Behavior

On Ride Screen:

1. Fetch current user's `groupId`.
2. Subscribe to Firestore:
   - `liveLocations` where groupId == current group
3. Render map markers for all group members.
4. Update markers when snapshot updates.

### Map Requirements

- Use `react-native-maps`
- Center map on current user
- Current user marker: blue
- Other users: red
- No clustering
- No polyline
- No route drawing

---

# 4. Screens

1. Splash Screen
2. Login Screen
3. Home Screen
   - Create Group button
   - Join Group input + button
4. Ride Screen
   - Map view
   - Exit button

No additional UI complexity required.

---

# 5. Folder Structure (Mandatory)
/src
/screens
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
- All Firebase logic inside `/services`
- No Firebase calls directly inside UI components

---

# 6. State Management

Use:
- React hooks (useState, useEffect)

Do NOT use:
- Redux
- MobX
- Context API (unless minimal)

Keep it simple.

---

# 7. Error Handling

Must handle:

- Location permission denied
- OTP failure
- Invalid group ID
- Group full
- Firestore write failure
- Network error

Use simple alert messages.

---

# 8. Performance Requirements

- Location update interval: 3 seconds
- Firestore write: every 3 seconds
- Snapshot listeners must unsubscribe on screen exit

---

# 9. Definition of Done

The app is complete when:

1. Installed on one Android and one iPhone.
2. Both users log in successfully.
3. One creates a group.
4. Other joins the group.
5. When one device moves:
   - The other sees location update within 5 seconds.
6. No crashes during 10-minute manual ride test.

---

# 10. Explicit Non-Goals

The coding agent must NOT:

- Add route planning
- Add background location tracking
- Add analytics
- Add push notifications
- Add animations
- Add monetization
- Add custom backend
- Add extra features not defined above

---

# 11. Development Order (Mandatory)

Build in this order:

1. Firebase configuration
2. Authentication
3. Group creation / join
4. Basic Ride Screen
5. Location polling
6. Firestore sync
7. Map rendering
8. Error handling

---

# 12. Deliverables

- Fully runnable Expo project
- Clean modular structure
- No TODO comments
- No pseudo-code
- All imports resolved
- Runs on physical Android + iOS devices