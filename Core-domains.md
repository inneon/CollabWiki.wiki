This document outlines the main domains that make up the CollabWiki product. These domains help us separate responsibilities clearly and guide implementation as the system grows. We aim to keep domains cohesive, loosely coupled, and shaped by actual needs.

# 1. Content (Pages, Documents, Media)
This is the core domain where user-generated content lives.

* Pages contain titles, body content (markdown or rich text), metadata (tags, timestamps), and links to other pages.
* Media includes images and other files that can be uploaded and embedded in pages.
* Documents may evolve as a distinct concept (e.g. versioned snapshots, PDFs), but for now, pages are our primary unit of content.

All content items should support ownership, linking, and some form of basic search or organization.

# 2. Users
This domain handles user identity and authentication.

* Each user has a profile (username, avatar, preferences).
* Basic auth flows include sign-up, login, and third-party login where relevant. 

This can be fairly isolated unless we discover we need roles, teams, or organization-level concepts.

# 3. Permissions
This domain governs access control across content.

* Permissions are scoped to individual pages (private, shared, or public).
* Users can have roles like owner, editor, viewer, or commenter on a given page.
* Sharing may eventually include invite links or collaborator lists.

This is a distinct domain from Users and Content, as permissions are about relationships between users and content, not properties of either alone.

# 4. Collaboration (Live Editing)
This domain enables real-time interaction with content.

* Users can edit the same page simultaneously.
* We track presence, live cursors, and synced content updates.
* The editing model will use CRDTs, OT, or another strategy to handle concurrent changes.

We treat this separately from static editing and persistence — it’s about interaction, not storage.

# 5. Chat and Comments
This domain provides lightweight communication around content.

* Page-level chat allows collaborators to discuss content in real-time or asynchronously.
* Inline comments may be supported later as a deeper form of interaction.

Messages, threads, and presence live in this domain, distinct from both editing and permissions.

# 6. Navigation and Linking
This domain helps users move through and understand the structure of their content.

* Pages can link to each other (wiki-style).
* Tags or categories group related pages.
* Backlinks and page references enhance discoverability.

This may start simple but can evolve to include features like graph views or related-page suggestions.

# 7. Versioning and History
This domain supports change tracking over time.

* Pages may support versioning or snapshotting.
* Users can view history and restore past versions.

This is not essential for MVP but may become important as collaboration deepens.

