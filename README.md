# PrivateOrganizer

What: Self-hosted personal productivity suite: bookmarks, tasks, notes, calendar, documents, RSS reader, webtools, messaging. 

Release: under continuous development, no date set. 

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)

PrivateOrganizer is a self-hosted web application that combines essential productivity tools in one private, unified workspace: bookmarks, tasks, notes, calendar, documents, RSS reader, webtools, and messaging.

## Modules

### Bookmarks
Organize and manage your bookmarks with folders, tags, and search.

### Folders 
Create nested folder structures with custom colors.
- Drag & Drop: Move bookmarks between folders by dragging.
- Import/Export: Import bookmarks from browser HTML exports, export to HTML or JSON backup.
- Search: Find bookmarks by title, URL, description, or tags.
- Views: Switch between grid and list views
- Right-Click Menu: Quick actions via context menu (move, tag, edit, delete)
- Sharing: Share folders with other users (read or write access)

### Tasks
- A full-featured task management system with smart collections.
- Task Lists: Organize tasks into color-coded lists
- Smart Collections:
- Today - tasks due today
- This Week - tasks due within 7 days
- Important - high and medium priority tasks
- All Tasks - complete task overview
- Task Details: Priority levels, start/due dates, location, URL, tags, and notes
- Completion Tracking: Collapsible completed tasks section
- Sharing: Share task lists with other users (read or write access)

### Notes
Rich text note-taking with categories and auto-save.
- Rich Text Editor: Powered by TipTap with full formatting support Bold, italic, underline, strikethrough
- Headings and lists
- Blockquotes and code blocks
- Text alignment and links
- Categories: Organize notes with color-coded categories
- Pinned Notes: Pin important notes to the top
- Auto-Save: Notes are saved automatically as you type
- Search: Full-text search across all notes

### Calendar
Visual calendar for events and task due dates.
- Month View: Clean calendar grid with event display
- Multiple Calendars: Create separate calendars with colors and visibility toggles
- Events: Create events with time, location, URL, and description
- Task Integration: See task due dates from the Tasks module
- Quick Navigation: Mini calendar sidebar for date selection

### Documents
File manager for storing and organizing files.
- File Types: PDF, Word (DOC/DOCX), Excel (XLS/XLSX), and text files
- Upload: Drag and drop file upload
- Folders: Organize files in folders with grid and list views
- Storage Quotas: Per-user storage limits (configurable by admin, 100MB default)
- Download: Signed URLs for secure file downloads
- Search: Find documents by name

### RSS Reader
Subscribe to RSS and Atom feeds to read articles in one place.
- Feed Subscriptions: Subscribe via URL with feed preview before confirming; edit feed name, URL, description, and category at any time
- Subscribed Feeds: Dedicated list view showing all feeds with name, description, category, and Edit/Delete actions
- Categories: Organize feeds into color-coded, collapsible categories
- Article Reader: Sanitized HTML content with clean prose typography
- Unread Tracking: Unread counts per feed and category in the sidebar
- Actions: Mark read/unread, star/unstar, mark all as read
- Refresh: Refresh individual feeds or all feeds at once, fetches only new articles
- Mobile: Responsive layout with sheet-based sidebar

### Webtools
Built-in interactive tools organized by category, with admin-only sections and a visual icon picker.
- Network: IP Subnet Calculator
- Domain Tools: WHOIS/RDAP Lookup, DNS Lookup, DNS & IP Tools (ASN, Ping, CNAME, Dig, IP Details, IP Location, MAC Vendor, MX, Reverse DNS, SPF), HTTP Header Checker, SSL Info Checker
- Cryptography: Cipher Generator (Pigpen/Masonic, Templar, Caesar) with alphabet reference charts, Hash Generator & Verifier (MD5, SHA-1, SHA-256, SHA-512)
- Steganography: Image Steganography with LSB encoding/decoding
- Image Analysis: Image Metadata Extractor (EXIF/IPTC/XMP), EXIF Cleaner
- Password & Audit Tools: Generate Passwords (configurable length/charset, entropy meter, CSPRNG), Hash Checker (MD5/NTLM/SHA-1/SHA-256 → plaintext via Weakpass), Breach Checker (password SHA-1 k-anonymity lookup via Weakpass + email breach check via XposedOrNot), Leak Search COMB (search 3.2 billion credentials from the COMB dataset via ProxyNova)
- Document Tools: NTLM Hash Capture PDF, PDF File Embedder, OCR Text Extractor, CV Generator (fill-in résumé builder with live preview, accent colors, print-to-PDF export, and local auto-save + named drafts to continue later — fully client-side)
- External Links: Add links to external tools that open in a new tab
- Admin-Only Sections: Hide sections from regular users (e.g. security/pentesting tools)
- Section Icons: 10 unique icons selectable via visual picker in create/edit dialogs

### Messaging
Internal messaging between users.
- Send Messages: Contact any user by username or email
- Inbox/Sent: Tabbed message views with read/unread status
- Replies: Reply directly to received messages
- Notifications: Unread count badge on profile avatar
- Feedback: Dedicated feedback button sends messages directly to admins

### Sharing
Share content across users.
- Shareable: Bookmark folders, task lists, note categories, calendars, and document folders
- Access Levels: Read or write permissions per share
- Invites: Accept invites via link
- Shared Page: Dedicated page to view all content shared with you

### Trash
Global trash for all modules.
- Restore: Bring back accidentally deleted items
- Permanent Delete: Remove items forever with confirmation
- Empty Trash: Clear all deleted items at once
- Organized View: Filter by item type (bookmarks, tasks, notes, calendar, documents, RSS)

### Admin Features
- User Management: Create, edit, and delete users with auto-confirm option
- Statistics Dashboard: User counts, content breakdown, storage usage, task completion rate, recent activity
- Admin Inbox: View feedback messages from users
- Storage Quotas: Configure per-user storage limits
- hCaptcha: Login protection against bots and credential stuffing

### Security
- Row Level Security (RLS) on all database tables
- Server-side authentication checks on every action
- DOMPurify for HTML sanitization (RSS article content)
- hCaptcha protection on login forms
- Soft delete with trash system (no accidental permanent data loss)


<hr>
<center><b>Login screen:</b></center>
<img width="2829" height="1597" alt="login" src="https://github.com/user-attachments/assets/2d0f1f19-ca06-4558-8832-f755248a2692" />
<br>
<b>Mainpage:</b>
<img width="2829" height="1586" alt="main" src="https://github.com/user-attachments/assets/85fedd51-6e83-4770-a966-646ac95eb62d" />
<br>
<b>Bookmark backup feature + browser plugin to add directly to the organizer:</b>
<img width="2829" height="1580" alt="BOOKMARKS" src="https://github.com/user-attachments/assets/3788406d-e6c3-447e-833f-43ee616ed0fd" />
<br>
<b>Tasks / To-do management feature:</b>
<img width="2829" height="1588" alt="tasks" src="https://github.com/user-attachments/assets/8618fc25-39f8-466d-bff5-ddfc433324d4" />
<br>
<b>RSS reader:</b>
<img width="2829" height="1586" alt="rss" src="https://github.com/user-attachments/assets/c408c1b6-be5c-4b05-aedd-9a3ad0462197" />
<br>
<b>Notes Feature: </b>
<img width="2829" height="1586" alt="notes" src="https://github.com/user-attachments/assets/af64ffaf-810d-408c-bcf2-6c552446bccc" />
<br>
<b>Calender feature:</b>
<img width="2829" height="1565" alt="calender" src="https://github.com/user-attachments/assets/7e05403f-ba22-4bf8-a525-31665e17b8f6" />
<br>
<b>Document feature: upload your documents that you want to save.</b>
<img width="2829" height="1583" alt="documents" src="https://github.com/user-attachments/assets/195d4961-869a-4f16-b347-351e0abd44fe" />
<br>
<b>Trash feature: if you delete anything from any of the above, it will land in trash first just in case you deleted something wrong.</b>
<img width="1860" height="944" alt="trash" src="https://github.com/user-attachments/assets/7baabaa8-c954-48c7-9f4e-286d9ce31638" />
<br>
<b>Webtools:</b>
<img width="2829" height="1591" alt="webtools-overview" src="https://github.com/user-attachments/assets/7fbc22f5-3333-4616-8df1-9f91b002a65c" />
</center>
