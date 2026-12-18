# QA Test Plan — Living Links

**Project:** Living Links (real-estate web platform)
**Repository:** https://github.com/Priyansh-0-1/Living_Links
**Stack:** HTML/CSS/JavaScript frontend · Node.js + Express backend · MySQL · session-based auth (bcrypt)
**Prepared:** 18 December 2026 · **Version:** 1.0

---

## 1. Objective
Verify that Living Links works correctly, securely and usably for three roles — guest, registered user and admin — across browsers and screen sizes, and that no critical defect reaches a deployed build.

## 2. Scope

### In scope
- Public pages: home (`index.html`), property pages (`property-1.html` … `property-5.html`), enquiry (`enquiry.html`), add listing (`addlisting.html`), neighbourhood explorer (`neighborhood.html`)
- Authentication: register, login, logout, session check (`/register`, `/login`, `/logout`, `/check-session`)
- User area: profile view/update, my listings, my enquiries (`/user/profile`, `/user/listings`, `/user/enquiries`, `/user/update-profile`)
- Enquiries: submit and view (`/submit-enquiry`, `/get-enquiries`)
- Admin: login, dashboard, users, enquiries, properties (`/admin/login`, `/admin/check-auth`, `/admin/users`, `/admin/enquiries`, `/admin/properties`, status change, deletes)
- API behaviour, security, responsive layout, accessibility, basic performance

### Out of scope
- Load/stress testing beyond a light sanity check
- Google Maps rendering with a real API key (only the no-key fallback is tested until a key is configured)
- Third-party services (fonts, CDNs) beyond checking the page degrades gracefully if they fail

## 3. Test environment
| Item | Detail |
|---|---|
| App | `node --env-file=.env server.js` from `homeverse-master/Backend` |
| Database | MySQL, `living_links` schema, seeded test data (never production data) |
| Config | `.env` from `.env.example`; `Frontend/js/config.js` with empty `API_BASE_URL` (same origin) |
| Browsers | Chrome, Edge, Firefox (latest); Safari if available |
| Devices/viewports | Desktop 1440px, tablet 768px, mobile 390px and 360px |
| Tools | Browser DevTools, Postman (API), Lighthouse, WAVE or axe (accessibility) |
| Test accounts | 1 admin (via `ADMIN_*` env vars), 2 normal users, 1 disabled user |

## 4. Entry and exit criteria
**Entry:** app starts cleanly, database seeded, test accounts created, build is the latest `main`.
**Exit:** all P1 test cases pass; no open Critical/High bugs; Medium bugs logged with workarounds; smoke suite passes on Chrome desktop + mobile viewport.

## 5. Test types
Functional · Negative/boundary · API · Security · Usability · Responsive · Accessibility · Performance (Lighthouse) · Regression (smoke suite after every fix)

## 6. Risk areas (test these hardest)
1. **Auth & authorisation** — admin endpoints reachable by normal users or guests (IDOR/privilege escalation)
2. **Session handling** — session not cleared on logout, back-button access after logout, session fixation
3. **Input handling** — SQL injection and XSS through every form field
4. **Data integrity** — enquiries/listings saved against the wrong user, duplicate registrations
5. **Config** — app must work deployed (no hard-coded localhost), Maps page must not break without a key

## 7. Test cases

### 7.1 Authentication (AUTH)
| ID | Case | Expected |
|---|---|---|
| AUTH-01 | Register with valid details | Account created, can log in |
| AUTH-02 | Register with existing email/username | Clear error, no duplicate account |
| AUTH-03 | Register with invalid email format | Validation error, nothing saved |
| AUTH-04 | Register with empty fields / very long inputs (500+ chars) | Rejected gracefully, no crash |
| AUTH-05 | Login with correct credentials | Session created, redirected, name shown |
| AUTH-06 | Login with wrong password / unknown user | Generic error, no hint which field was wrong |
| AUTH-07 | Login with SQL injection payloads (`' OR '1'='1`, `admin'--`) | Login fails, no data leaked |
| AUTH-08 | Logout, then press Back / revisit profile URL | Redirected to login, no cached private data |
| AUTH-09 | Access `/user/profile` without logging in | 401/redirect, no data |
| AUTH-10 | Passwords stored hashed (check DB) | bcrypt hashes only, never plain text |
| AUTH-11 | Repeated failed logins (10+) | Behaviour recorded; rate-limiting recommended if absent |

### 7.2 Public pages & listings (PUB)
| ID | Case | Expected |
|---|---|---|
| PUB-01 | Home page loads, all sections/images render | No broken images, no console errors |
| PUB-02 | Every nav/footer link clicked | No 404s, no dead `#` links |
| PUB-03 | Each property page (1–5) opens with correct details | Content matches listing |
| PUB-04 | Add listing with valid data (logged in) | Listing saved and visible |
| PUB-05 | Add listing with missing/invalid price, negative price, text in numeric fields | Validation errors, nothing saved |
| PUB-06 | Add listing while logged out | Blocked/redirected to login |
| PUB-07 | XSS payload in listing title/description (`<script>alert(1)</script>`) | Rendered as text, script never runs |

### 7.3 Enquiries (ENQ)
| ID | Case | Expected |
|---|---|---|
| ENQ-01 | Submit enquiry with valid details | Saved; appears in admin enquiries |
| ENQ-02 | Submit with invalid email/phone, empty message | Validation errors |
| ENQ-03 | Submit very long message (5000 chars) | Handled without truncation errors/crash |
| ENQ-04 | Double-click submit rapidly | Only one enquiry created (or duplicates logged as bug) |
| ENQ-05 | User views own enquiries (`/user/enquiries`) | Only own enquiries shown, never another user's |

### 7.4 User profile (USR)
| ID | Case | Expected |
|---|---|---|
| USR-01 | View profile after login | Correct own details |
| USR-02 | Update profile fields, reload | Changes persist |
| USR-03 | Update with invalid email / empty name | Validation error, old data intact |
| USR-04 | Change user ID in API request to another user's | Cannot view/edit another user's data (IDOR check) |
| USR-05 | My listings shows only own listings | Correct filtering |

### 7.5 Admin (ADM)
| ID | Case | Expected |
|---|---|---|
| ADM-01 | Admin login with correct credentials | Dashboard loads with stats |
| ADM-02 | Normal user opens admin pages / calls `/admin/*` APIs | 403/redirect, no data |
| ADM-03 | Guest calls `/admin/users`, `/admin/enquiries` directly | 401/403 |
| ADM-04 | Admin disables a user; that user tries to log in | Login blocked with clear message |
| ADM-05 | Admin deletes a user / enquiry | Removed; lists refresh; related data handled |
| ADM-06 | Delete with non-existent ID (`/admin/enquiry/99999`) | Clean 404, no crash |
| ADM-07 | Admin logout, then revisit dashboard URL | Redirected to admin login |

### 7.6 Neighbourhood explorer (MAP)
| ID | Case | Expected |
|---|---|---|
| MAP-01 | Open page with no Maps API key configured | Friendly notice shown, page otherwise works, no console crash |
| MAP-02 | Search an address with no key | Notice shown, no unhandled error |
| MAP-03 | With a valid key: search a known address | Street view updates to location |
| MAP-04 | With a valid key: search nonsense text | "Could not find location" message |

### 7.7 API tests (Postman) (API)
| ID | Case | Expected |
|---|---|---|
| API-01 | `POST /login` valid / invalid / missing fields | 200 / 401 / 400 with JSON errors |
| API-02 | `GET /check-session` with and without cookie | Correct logged-in state both ways |
| API-03 | `GET /admin/users` as guest, user, admin | 401 / 403 / 200 |
| API-04 | Malformed JSON body to any POST | 400, server stays up |
| API-05 | Wrong HTTP method on an endpoint | 404/405, no crash |
| API-06 | Response bodies contain no passwords/hashes | No credential fields anywhere |

### 7.8 Responsive, accessibility, performance (UI)
| ID | Case | Expected |
|---|---|---|
| UI-01 | Every page at 360px, 390px, 768px, 1440px | No horizontal scroll, no clipped/overlapping content |
| UI-02 | Keyboard-only navigation | All actions reachable, visible focus |
| UI-03 | Images have alt text; form labels present | axe/WAVE: no critical violations |
| UI-04 | Colour contrast of body text | ≥ 4.5:1 |
| UI-05 | Lighthouse on home + login | Performance/Accessibility scores recorded; target ≥ 80 |
| UI-06 | Slow 3G throttling | Pages usable, no blank-screen lockup |

## 8. Smoke suite (run after every change, ~10 min)
AUTH-01, AUTH-05, AUTH-06, AUTH-08, PUB-01, PUB-04, ENQ-01, USR-02, ADM-01, ADM-02, MAP-01, UI-01 (mobile home page).

## 9. Bug reporting
Every bug logged with: ID, title, severity (Critical/High/Medium/Low), environment (browser, viewport, account role), steps to reproduce, expected vs actual, screenshot/video, and the API request/response if relevant.
**Severity guide:** Critical = security breach/data loss/app down · High = core flow broken · Medium = feature impaired with workaround · Low = cosmetic.

## 10. Schedule (suggested)
| Day | Activity |
|---|---|
| 1 | Environment setup, smoke suite, AUTH + PUB cases |
| 2 | ENQ, USR, ADM cases + API collection in Postman |
| 3 | Security checks (injection, XSS, IDOR), responsive + accessibility |
| 4 | Bug retest, regression smoke run, test summary report |

## 11. Deliverables
Executed test cases with pass/fail, Postman collection, bug list with severities, Lighthouse reports, and a one-page test summary (coverage, pass rate, open risks, release recommendation).
