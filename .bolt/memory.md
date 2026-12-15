# Project memory

## Product intent & audience

- TUMBAV1: a marketplace web app with product browsing, sign-in, seller dashboard, and admin tools (featured items, images, announcements, users, contact info management).
- Two-sided audience: buyers (browsing/purchasing) and sellers/admins (content and user management via dashboards).
- Backend is Supabase (auth, likely database/storage).

## Brand personality & voice

- Not yet established; no design or copy guidance provided by user.

## Visual design & UX direction

- No explicit direction yet. Repo contents should be inspected for existing styling system, components, and typography before proposing changes.
- Existing page structure implies standard marketplace patterns: product grid/listing pages, auth pages, role-gated dashboards (seller, admin).

## Decisions, constraints & rationale

- Full codebase cloned from GitHub repo `simonsaddick9-lang/TUMBAV1`; git commands blocked in environment, so zip-download approach was used — reuse that method for future syncs.
- Stack confirmed: React + TypeScript + Vite; dependencies installed and production build passes cleanly.
- Treat cloned repo as baseline for edits rather than re-scaffolding.
- Supabase integrations may involve credentials/keys — reference secure storage/config only; never write actual values into code, memory, or chat.
- `.bolt/prompt` absent/empty; no global user instructions to defer to yet.

## Open questions & assumptions

- Does the Supabase backend have an active project (URL/keys configured) or does the user need to supply connection config?
- Are the admin/seller pages fully wired to Supabase, or partially stubbed?
- What should be changed first — fixes, new features, or redesign?
- Branding (name meaning, logo, colors) still unknown.
- Confirm deployment target if/when asked to ship.