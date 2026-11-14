# Chat drafts and launcher shortcuts

## Unsent text drafts

Unsent text is saved separately for each conversation, connection, and agent profile.
A new conversation has its own draft slot until its first prompt. Drafts use encrypted
local storage and are excluded from backups. Attachments are not saved as drafts.

Normal typing is saved after a short pause. Leaving the chat or backgrounding the app
also requests a save. A force-stop before a write finishes can lose recent edits.
The existing send acceptance clears the saved draft; failed-send recovery remains available.
Blank text removes its draft. Logout, connection removal, and individual or bulk conversation
deletion remove the relevant drafts. At most 100 drafts per connection are retained for
30 days; older drafts are removed first. Individual prompts are never truncated.

## Launcher shortcuts

Long-press the app icon for **New Chat**, **History**, and recent conversations (launcher support required).

### Conversation privacy

Conversation shortcuts expose their titles to your Android launcher. They are selected
from the first recent-history page (up to 50 rows, including server-backfilled pins),
with pinned conversations first and the remaining slots filled by recency. The launcher
quota includes the two static actions. Hidden, archived, cron, bot-room, subagent, and
child sessions are excluded. Only the current connection and agent profile are published;
scope changes and logout retire their shortcuts. Home-screen copies pinned by a launcher
cannot be deleted by the app; they are disabled and their labels/targets are scrubbed.

Opening a conversation shortcut requires a live metadata check in its original scope.
Unavailable, no-longer-recent, or deleted targets fall back to History rather than opening
a same-id conversation on another server/profile. New Chat and History remain available
without recent-conversation publishing. Share-sheet targets and voice shortcuts are not included.
