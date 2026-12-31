# Filling in create.roblox.com through the browser

Done this way for two games in December 2026. Page layouts move: read what is there, use this for the order and the traps.

## 1. Before
- Use the browser where the **owner is already signed in** (Claude in Chrome, or the built-in browser after they signed in themselves). Sign-in page? Stop and ask them.
- `RELEASE.md` and the pictures are ready. The game was published once from Studio.
- Ask once: "I'll fill in the page of <game> on create.roblox.com: texts, settings, pictures, questionnaire up to Send. OK?"
- No browser tool? Give the owner the texts in the order of the pages below, one page at a time.

## 2. How to work there
1. Open `https://create.roblox.com/dashboard/creations`, click the game's tile. **Check the game's name on the page** before the first change, and after every jump.
2. Pages are slow: wait about 5 seconds, then read the page text *and* take one screenshot.
3. Click by element reference, not by coordinates; the layout jumps while loading.
4. Fill in, press **Save**, take a screenshot, **reload and read back**. Several pages show the new value and forget it when Save was missed.
5. Put steps you are sure of into one batch; look again after each Save.
6. Never press Public, Release, Send, Pay or Buy. Close cookie banners with "decline".

Pages (the number of the game is in the address):
| Page | Address after `/dashboard/creations/experiences/<game id>/` |
| --- | --- |
| Overview | `overview` |
| Game details: name, texts, genre | `game-details` |
| Audience and account checks | `manage-audience` |
| Questionnaire | `content-rating` |
| Devices | `places/<place id>/configure` |
| Server size | `places/<place id>/access` |
| Icon, thumbnails, videos | `places/<place id>/icon`, `places/<place id>/thumbnails`, "Videos" in the same menu |
| Errors | `analytics/errors` |

## 3. Game details
Name, description, promotional text, genre, then subgenre (its list appears after the genre). Save.
- **Genre can be changed only once in 30 days.** Settle it with the owner first.
- Promotional text is a beta and very short. If the field refuses it, shorten.

## 4. Place settings
- **Devices:** computer, phone, tablet; console only if tested. Save.
- **Server size:** triple-click the number field, type, Save. Fill for the feeling: 6 to 10 for a small room, 12 to 20 for a big map. The place file may hold its own value: make them agree.
- **Permissions:** leave copying off and gear types empty.

## 5. Icon and thumbnails
- **Icon:** 512 x 512 into the file field, Save. It goes to review and shows later.
- **Thumbnails have two tabs:** *Home Page* (what people see while browsing) and *Experience Detail Page* (the game's own page, up to 10).
- **The trap that cost two failed uploads:** both tabs share one hidden file field, and *the button pressed last decides where the picture goes*. Press **Upload thumbnail** in the
  right tab first, then give the file to the field, then wait 5 to 6 seconds. A file given without pressing the button disappears without an error. The field may not exist until the button is pressed.
- Use the browser tool's file upload. Do not end up in the computer's own file window: page tools cannot see it.
- **Uploading does not switch a picture on.** On Home Page tick **Active**, then Save.
- How many active? Roblox's docs say 2 to 5, and personalization starts at two. The page itself suggested one until a game has about 1,000 daily players, because
  few views split five ways say nothing. New game: one or two. Test the others with ads or later.
- Order on the detail page: drag, Save.
- "Alt" text: one plain sentence per picture.
- Many pictures or many games: Open Cloud can set all three (docs: cloud/guides/experience-icons-and-thumbnails). It was not used here; the browser was enough.

## 6. Videos
Place menu > Videos. mp4, wait for the upload to finish before leaving. 3 uploads a month, and refused ones count: check [trailer.md](trailer.md) first.
Only on phones and computers; not on console.

## 7. Passes and developer products
**By hand or browser:** creations > game > Monetization > Passes (bought once) or Developer Products (bought again and again) > Create. Picture up to 512 x 512 with nothing important
in the corners (it is cut round), name, text, category, price. Then "..." > Copy Asset ID.

**Many items: Open Cloud through the Studio connection**, no key needed (`open_cloud_invoke`, `bodyEncoding: "multipart"`):
| | Create | Change |
| --- | --- | --- |
| Pass | `POST /game-passes/v1/universes/<game id>/game-passes` | `PATCH .../game-passes/<id>` |
| Product | `POST /developer-products/v2/universes/<game id>/developer-products` | `PATCH .../developer-products/<id>` |

Fields, all as text: `name`, `description`, `price`, `isForSale`, `isManagedPricingEnabled`; the picture goes along as the file `imageFile`. The person grants the permission in Assistant's settings and shares the folder.
1. Show the owner the table with names, prices and pictures. Wait for the yes. **Items can't be deleted.**
2. Create **one**, off sale (`isForSale: "false"`), read it back, then the rest.
3. Write ids into the one config file by script, never by typing. A pass's shop id and its picture's id are different numbers.
4. On sale one by one after the game side works, each with the owner's yes.
5. Managed pricing is on for new items: say so to the owner.

## 8. Chat, languages, social links
- Voice and chat settings: leave what is there, unless the game needs it. What you choose must match the questionnaire.
- Social links and a community need the owner's accounts and age: offer, don't add.

## 9. Account checks
Manage Audience shows what is missing (age check, ID, 2-step verification, subscription or fee, plays so far). Report it as a list. Only the owner does them.

## 10. Report
A table: page, what it says now (read back), what waits for the owner. Name anything that is "in review".
