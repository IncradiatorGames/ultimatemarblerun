# 15 · Privacy policy + deletion page (draft, 11-18)

Two pages ready to replace the website's (`Recordings\github_page\`):
- **`privacy.html`**: the full policy, in place of the skeleton. It covers everything the game sends (from a read-through of the code on 11-18), including the four lines on the release list: the supporters and founder count, the launch badge, the Mars and Andromeda counts, and the likes-based music awards.
- **`delete-account.html`**: the live page's steps kept, with **"What we keep: Nothing on our servers" replaced by what really stays** (shared totals, other players' remixes, the provider's backups, your device, Google's purchase record).

## Fill in before uploading
- **[DATE]**: the day you upload it (in privacy.html).
- **[N] days** for the provider's backups (both pages): Supabase Pro keeps daily backups for **7 days**, and the free plan has none. Put **7** once you're on Pro (release list item 22).

## True only once other items are done
| Line in the policy | Depends on |
|---|---|
| "A machine you make private, or one taken down by a moderator, is no longer shown or **served**" | **`Server\40_private_files.sql` (was 38b) + the game update** (item 14, part B). Both **done 12-04**. **But not instantly:** the delivery network's saved copies can still be handed out for a while (14_plan.md, the 12-04 late block). **With `Server\41_drop_saved_copies.sql` run on Pro, it's within a minute:** say "...is no longer shown, and stops being served within a minute". Without it, say how long the copies last once that's measured. **12-05: you plan Pro once the app starts making sales, so this page may go up while you're still on the free plan.** Then this line must say how long the copies can last (still being measured), not "within a minute". [N] needs a free-plan sentence too, because the free plan has no backups. **12-05 morning: DONE for the free plan.** Copies were still handed out 9+ hours later, so the line now says the server stops sending the machine straight away, and a temporary copy can still reach someone with its exact download address "for a while". The deletion page got the same "Temporary copies" line under "What stays". **Once part 41 runs on Pro**, change both to "within a minute". |
| "Reports other players made about you, and your name in machine credits" deleted | **38a** (item 14) |
| The "How long we keep it" list | **38a's** retention periods. If you change the periods, change these lines. |
| "No ads and no analytics or tracking tools" | **Item 9** (Unity hardware statistics off) and Unity engine diagnostics off (see item 17's note) |
| "Packs bought on Google Play can be restored" (deletion page) | Item 11's restore test |
| "Remixes... They credit `"a deleted player`"" | DECIDED 11-18 (14_plan.md); 38a + the game update (installed 11-18) |

## Also
- The game needs a link to this page **inside the app** (item 13b), and the store listing needs its address (item 18).
- One line fits better on Play's form than on this page: the bug report is optional and sent only when you tap Send.
