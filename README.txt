JACK THIEF WEBSITE — FIRST PREVIEW

Open index.html in a modern browser to view the responsive website prototype.

WHAT WORKS IN THIS PREVIEW
- Create player profiles by name (saved in this browser's local storage)
- Maximum five profiles in this local demo
- Starting balance of 30,000 virtual coins
- Demo round entry fee of 10,000 per player
- Local admin gift control
- Private-hand visual layout (sample cards only)

IMPORTANT LIMITATION
This is a front-end preview, not yet an online multiplayer website. Profiles and balances are stored only in the current browser on the current device. Friends on other devices cannot see the same lobby or balances yet. The game does not yet implement real Jack Thief card dealing, turn logic, or win/loss settlement.

NEXT STEP FOR CLOUD MULTIPLAYER
Connect a Supabase project (free tier) and implement authenticated player identities, database tables, row-level security, server-side wallet transactions, room membership, and realtime game events. Do not put a Supabase service-role key in browser code. Admin gifting must be authorized server-side.

The 10,000 entry fee and all balances are virtual game points only; this preview does not support real-money gambling, deposits, or withdrawals.
