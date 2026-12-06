# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: Booking.spec.ts >> a room without TV does not show the TV icon
- Location: tests/Booking.spec.ts:15:1

# Error details

```
Error: expect(locator).toHaveCount(expected) failed

Locator:  locator('div.card.h-100.shadow-sm.room-card')
Expected: 2
Received: 3
Timeout:  5000ms

Call log:
  - Expect "toHaveCount" locator('div.card.h-100.shadow-sm.room-card') with timeout 5000ms
  - waiting for locator('div.card.h-100.shadow-sm.room-card')
    3 × locator resolved to 0 elements
      - unexpected value "0"
    11 × locator resolved to 3 elements
       - unexpected value "3"

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - generic [ref=e3]:
    - navigation [ref=e4]:
      - generic [ref=e5]:
        - link "Shady Meadows B&B" [ref=e6] [cursor=pointer]:
          - /url: /
        - list [ref=e9]:
          - listitem [ref=e10]:
            - link "Rooms" [ref=e11] [cursor=pointer]:
              - /url: /#rooms
          - listitem [ref=e12]:
            - link "Booking" [ref=e13] [cursor=pointer]:
              - /url: /#booking
          - listitem [ref=e14]:
            - link "Amenities" [ref=e15] [cursor=pointer]:
              - /url: /#amenities
          - listitem [ref=e16]:
            - link "Location" [ref=e17] [cursor=pointer]:
              - /url: /#location
          - listitem [ref=e18]:
            - link "Contact" [ref=e19] [cursor=pointer]:
              - /url: /#contact
          - listitem [ref=e20]:
            - link "Admin" [ref=e21] [cursor=pointer]:
              - /url: /admin
    - generic [ref=e25]:
      - heading "Welcome to Shady Meadows B&B" [level=1] [ref=e26]
      - paragraph [ref=e27]: Welcome to Shady Meadows, a delightful Bed & Breakfast nestled in the hills on Newingtonfordburyshire. A place so beautiful you will never want to leave. All our rooms have comfortable beds and we provide breakfast from the locally sourced supermarket. It is a delightful place.
      - link "Book Now" [ref=e28] [cursor=pointer]:
        - /url: "#booking"
    - generic [ref=e29]:
      - generic [ref=e33]:
        - heading "Check Availability & Book Your Stay" [level=3] [ref=e34]
        - generic [ref=e36]:
          - generic [ref=e37]:
            - generic [ref=e38]: Check In
            - textbox [ref=e41]: 06/12/2026
          - generic [ref=e42]:
            - generic [ref=e43]: Check Out
            - textbox [ref=e46]: 07/12/2026
          - button "Check Availability" [ref=e49] [cursor=pointer]
      - generic [ref=e52]:
        - generic [ref=e53]:
          - heading "Our Rooms" [level=2] [ref=e54]
          - paragraph [ref=e55]: Comfortable beds and delightful breakfast from locally sourced ingredients
        - generic [ref=e56]:
          - generic [ref=e58]:
            - img "Single Room" [ref=e60]
            - generic [ref=e61]:
              - heading "Single" [level=5] [ref=e62]
              - paragraph [ref=e63]: Aenean porttitor mauris sit amet lacinia molestie. In posuere accumsan aliquet. Maecenas sit amet nisl massa. Interdum et malesuada fames ac ante.
              - generic [ref=e65]:
                - generic [ref=e66]:
                  - generic [ref=e67]: 
                  - text: TV
                - generic [ref=e68]:
                  - generic [ref=e69]: 
                  - text: WiFi
                - generic [ref=e70]:
                  - generic [ref=e71]: 
                  - text: Safe
            - generic [ref=e72]:
              - generic [ref=e73]: £100 per night
              - link "Book now" [ref=e74] [cursor=pointer]:
                - /url: /reservation/1?checkin=2026-12-06&checkout=2026-12-07
          - generic [ref=e76]:
            - img "Single Room" [ref=e78]
            - generic [ref=e79]:
              - heading "Double" [level=5] [ref=e80]
              - paragraph [ref=e81]: Vestibulum sollicitudin, lectus ac mollis consequat, lorem orci ultrices tellus, eleifend euismod tortor dui egestas erat. Phasellus et ipsum nisl.
              - generic [ref=e83]:
                - generic [ref=e84]:
                  - generic [ref=e85]: 
                  - text: TV
                - generic [ref=e86]:
                  - generic [ref=e87]: 
                  - text: Radio
                - generic [ref=e88]:
                  - generic [ref=e89]: 
                  - text: Safe
            - generic [ref=e90]:
              - generic [ref=e91]: £150 per night
              - link "Book now" [ref=e92] [cursor=pointer]:
                - /url: /reservation/2?checkin=2026-12-06&checkout=2026-12-07
          - generic [ref=e94]:
            - img "Single Room" [ref=e96]
            - generic [ref=e97]:
              - heading "Suite" [level=5] [ref=e98]
              - paragraph [ref=e99]: Etiam metus metus, fringilla ac sagittis id, consequat vel neque. Nunc commodo quis nisl nec posuere. Etiam at accumsan ex.
              - generic [ref=e101]:
                - generic [ref=e102]:
                  - generic [ref=e103]: 
                  - text: Radio
                - generic [ref=e104]:
                  - generic [ref=e105]: 
                  - text: WiFi
                - generic [ref=e106]:
                  - generic [ref=e107]: 
                  - text: Safe
            - generic [ref=e108]:
              - generic [ref=e109]: £225 per night
              - link "Book now" [ref=e110] [cursor=pointer]:
                - /url: /reservation/3?checkin=2026-12-06&checkout=2026-12-07
    - generic [ref=e112]:
      - generic [ref=e113]:
        - heading "Our Location" [level=2] [ref=e114]
        - paragraph [ref=e115]: Find us in the beautiful Newingtonfordburyshire countryside
      - generic [ref=e116]:
        - generic [ref=e120]:
          - generic [ref=e123]:
            - generic:
              - img:
                - generic [ref=e124] [cursor=pointer]
          - generic [ref=e127]:
            - generic [ref=e128]:
              - link "Pigeon" [ref=e129] [cursor=pointer]:
                - /url: https://pigeon-maps.js.org/
              - text: "|"
            - generic [ref=e130]:
              - text: ©
              - link "OpenStreetMap" [ref=e131] [cursor=pointer]:
                - /url: https://www.openstreetmap.org/copyright
              - text: contributors
        - generic [ref=e134]:
          - heading "Contact Information" [level=3] [ref=e135]
          - generic [ref=e136]:
            - generic [ref=e137]: 
            - generic [ref=e139]:
              - heading "Address" [level=5] [ref=e140]
              - paragraph [ref=e141]: Shady Meadows B&B, Shadows valley, Newingtonfordburyshire, Dilbery, N1 1AA
          - generic [ref=e142]:
            - generic [ref=e143]: 
            - generic [ref=e145]:
              - heading "Phone" [level=5] [ref=e146]
              - paragraph [ref=e147]: "012345678901"
          - generic [ref=e148]:
            - generic [ref=e149]: 
            - generic [ref=e151]:
              - heading "Email" [level=5] [ref=e152]
              - paragraph [ref=e153]: fake@fakeemail.com
          - separator [ref=e154]
          - heading "Getting Here" [level=4] [ref=e155]
          - paragraph [ref=e156]: Welcome to Shady Meadows, a delightful Bed & Breakfast nestled in the hills on Newingtonfordburyshire. A place so beautiful you will never want to leave. All our rooms have comfortable beds and we provide breakfast from the locally sourced supermarket. It is a delightful place.
    - generic [ref=e162]:
      - heading "Send Us a Message" [level=3] [ref=e163]
      - generic [ref=e164]:
        - generic [ref=e165]:
          - generic [ref=e166]: Name
          - textbox "Name" [ref=e167]
        - generic [ref=e168]:
          - generic [ref=e169]: Email
          - textbox "Email" [ref=e170]
        - generic [ref=e171]:
          - generic [ref=e172]: Phone
          - textbox "Phone" [ref=e173]
        - generic [ref=e174]:
          - generic [ref=e175]: Subject
          - textbox "Subject" [ref=e176]
        - generic [ref=e177]:
          - generic [ref=e178]: Message
          - textbox [ref=e179]
        - button "Submit" [ref=e181] [cursor=pointer]
    - contentinfo [ref=e182]:
      - generic [ref=e183]:
        - generic [ref=e184]:
          - generic [ref=e185]:
            - heading "Shady Meadows B&B" [level=5] [ref=e186]
            - paragraph [ref=e187]: Welcome to Shady Meadows, a delightful Bed & Breakfast nestled in the hills on Newingtonfordburyshire. A place so beautiful you will never want to leave. All our rooms have comfortable beds and we provide breakfast from the locally sourced supermarket. It is a delightful place.
            - generic [ref=e188]:
              - link "" [ref=e189] [cursor=pointer]:
                - /url: "#"
              - link "" [ref=e191] [cursor=pointer]:
                - /url: "#"
              - link "" [ref=e193] [cursor=pointer]:
                - /url: "#"
          - generic [ref=e195]:
            - heading "Contact Us" [level=5] [ref=e196]
            - list [ref=e197]:
              - listitem [ref=e198]:
                - generic [ref=e199]: 
                - text: Shady Meadows B&B, Shadows valley, Newingtonfordburyshire, Dilbery, N1 1AA
              - listitem [ref=e200]:
                - generic [ref=e201]: 
                - text: "012345678901"
              - listitem [ref=e202]:
                - generic [ref=e203]: 
                - text: fake@fakeemail.com
          - generic [ref=e204]:
            - heading "Quick Links" [level=5] [ref=e205]
            - list [ref=e206]:
              - listitem [ref=e207]:
                - link "Home" [ref=e208] [cursor=pointer]:
                  - /url: "#"
              - listitem [ref=e209]:
                - link "Rooms" [ref=e210] [cursor=pointer]:
                  - /url: "#"
              - listitem [ref=e211]:
                - link "Booking" [ref=e212] [cursor=pointer]:
                  - /url: "#"
              - listitem [ref=e213]:
                - link "Contact" [ref=e214] [cursor=pointer]:
                  - /url: "#"
        - separator [ref=e215]
        - generic [ref=e217]:
          - text: restful-booker-platform v2.2 Created by
          - link "Mark Winteringham" [ref=e218] [cursor=pointer]:
            - /url: http://www.mwtestconsultancy.co.uk
          - text: "- © 2019-26"
          - link "Cookie-Policy" [ref=e219] [cursor=pointer]:
            - /url: /cookie
          - text: "-"
          - link "Privacy-Policy" [ref=e220] [cursor=pointer]:
            - /url: /privacy
          - text: "-"
          - link "Admin panel" [ref=e221] [cursor=pointer]:
            - /url: /admin
  - alert [ref=e222]
```

# Test source

```ts
  1  | import { test, expect } from '../fixtures/Index';
  2  | import { RoomCard } from '../components/RoomCard';
  3  | import { MockRoom, mockRoomsResponse } from '../data/Rooms';
  4  | import { shortNameGuest, validGuest } from '../data/Guests';
  5  | 
  6  | // Expected TV icon comes from the room's features data
  7  | async function expectTvIndicator(card: RoomCard, room: MockRoom) {
  8  |   if (room.features.includes('TV')) {
  9  |     await expect(card.tvIndicator).toBeVisible();
  10 |   } else {
  11 |     await expect(card.tvIndicator).toHaveCount(0);
  12 |   }
  13 | }
  14 | 
  15 | test('a room without TV does not show the TV icon', async ({ homePage }) => {
  16 |   // Mocked in this browser only, so the real backend data is not changed
  17 |   await homePage.mockRooms(mockRoomsResponse);
  18 |   await homePage.goto();
  19 | 
  20 |   const rooms = mockRoomsResponse.rooms;
  21 |   expect(rooms.some((r) => r.features.includes('TV'))).toBe(true); // positive control exists
  22 |   expect(rooms.some((r) => !r.features.includes('TV'))).toBe(true);
  23 | 
> 24 |   await expect(homePage.cards).toHaveCount(rooms.length);
     |                                ^ Error: expect(locator).toHaveCount(expected) failed
  25 |   for (const [index, room] of rooms.entries()) {
  26 |     await expectTvIndicator(homePage.roomCard(index), room);
  27 |   }
  28 | });
  29 | 
  30 | test('check availability, book the first room for 2 nights and verify the booking', async ({
  31 |   api,
  32 |   homePage,
  33 |   reservationPage,
  34 |   stay,
  35 | }) => {
  36 |   const expectedRoomId = api.rooms[0].roomid;
  37 |  
  38 |   await test.step('check availability and open the first room', async () => {
  39 |     await homePage.goto();
  40 |     await homePage.checkAvailability(stay.checkin, stay.checkout);
  41 |  
  42 |     // The first card must link to the first room, carrying our dates
  43 |     await expect(homePage.firstRoomBookLink).toHaveAttribute(
  44 |       'href',
  45 |       new RegExp(`/reservation/${expectedRoomId}\\?checkin=${stay.checkin}&checkout=${stay.checkout}`),
  46 |     );
  47 |  
  48 |     await homePage.bookFirstRoom();
  49 |     await reservationPage.openBookingForm();
  50 |   });
  51 |  
  52 |   await test.step('names that are too short are rejected', async () => {
  53 |     await reservationPage.fillGuestDetails(shortNameGuest);
  54 |     await reservationPage.submit();
  55 |  
  56 |     await expect(reservationPage.firstnameLengthError).toBeVisible();
  57 |     await expect(reservationPage.lastnameLengthError).toBeVisible();
  58 |     expect(api.createdBookings, 'no booking should be created for invalid names').toHaveLength(0);
  59 |   });
  60 |  
  61 |   await test.step('submit valid details and verify the booking', async () => {
  62 |     await reservationPage.fillGuestDetails(validGuest);
  63 |     await reservationPage.submit();
  64 |  
  65 |     // What the page sent to the (mocked) server
  66 |     await expect.poll(() => api.createdBookings.length).toBe(1);
  67 |     expect(api.createdBookings[0]).toMatchObject({
  68 |       roomid: expectedRoomId,
  69 |       firstname: validGuest.firstname,
  70 |       lastname: validGuest.lastname,
  71 |       bookingdates: { checkin: stay.checkin, checkout: stay.checkout },
  72 |     });
  73 |  
  74 |     // What the user sees
  75 |     await expect(reservationPage.bookingConfirmed).toBeVisible();
  76 |     await expect(reservationPage.confirmedDates(stay.checkin, stay.checkout)).toBeVisible();
  77 |   });
  78 | });
  79 |  
```