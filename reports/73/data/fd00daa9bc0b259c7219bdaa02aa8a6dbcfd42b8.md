# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: Booking.spec.ts >> check availability, book the first room for 2 nights and verify the booking
- Location: tests/Booking.spec.ts:30:1

# Error details

```
Error: expect(locator).toHaveAttribute(expected) failed

Locator: locator('div.card.h-100.shadow-sm.room-card').first().getByRole('link', { name: /book now/i })
Expected pattern: /\/reservation\/901\?checkin=2026-12-20&checkout=2026-12-22/
Received string:  "/reservation/2?checkin=2026-12-20&checkout=2026-12-22"
Timeout: 5000ms

Call log:
  - Expect "toHaveAttribute" locator('div.card.h-100.shadow-sm.room-card').first().getByRole('link', { name: /book now/i }) with timeout 5000ms
  - waiting for locator('div.card.h-100.shadow-sm.room-card').first().getByRole('link', { name: /book now/i })
    3 × locator resolved to <a class="btn btn-primary" href="/reservation/1?checkin=2026-12-20&checkout=2026-12-22">Book now</a>
      - unexpected value "/reservation/1?checkin=2026-12-20&checkout=2026-12-22"
    11 × locator resolved to <a class="btn btn-primary" href="/reservation/2?checkin=2026-12-20&checkout=2026-12-22">Book now</a>
       - unexpected value "/reservation/2?checkin=2026-12-20&checkout=2026-12-22"

```

```yaml
- link "Book now":
  - /url: /reservation/2?checkin=2026-12-20&checkout=2026-12-22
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
  24 |   await expect(homePage.cards).toHaveCount(rooms.length);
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
> 43 |     await expect(homePage.firstRoomBookLink).toHaveAttribute(
     |                                              ^ Error: expect(locator).toHaveAttribute(expected) failed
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