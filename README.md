# WireSort Mobile

Phone camera wire sorting on a slot comb. The technician sorts the wire ends into the comb, slots the phone into the cradle, and the app reads every slot, matches each wire to the photo library and boxes the slots to lift group by group. The technician can choose which group to pick next; a check photo after each tie confirms the group came out cleanly.

Install on the phone: open https://mhh-ppkm.github.io/wiresort-mobile/ in the phone's own browser (Chrome on Android, Safari on iPhone, not inside WhatsApp or Telegram). A box at the top of the page shows the install steps for that phone:

- Android Chrome: tap **Install now** (or menu ⋮, Install app).
- iPhone Safari: Share, **Add to Home Screen**, Add.

After that WireSort opens from its own home screen icon, full screen, and works offline. New versions load by themselves the next time the app is opened with internet.


## Reference library (v8)

`ref/<wire_code>/` holds the photos from the shared Drive folder, one folder per wire code (51 codes, including DRAIN):

- `1.jpg`, `2.jpg`, `3.jpg`: the three library pictures for that code (bench camera, plate background).
- `phone.jpg`: one phone photo of the same wire, used only to test the library.

`lib-seed.json` is those photos already read by the app (colour signature plus a clear close-up). Every phone loads it on first start of v8 and fills all three picture slots of every code, so the comb read and the group picking use these pictures from the first harness. Seven of the 51 codes (BLACK/ORANGE/RED, BLACK/WHITE/BLUE, BLUE/RED/ORANGE, GREEN/ORANGE/RED, ORANGE/RED/BLUE, RED/WHITE/BLUE, WHITE/BLACK/BLUE) are not in harness AT-018-2; they are kept in the library for other harnesses.

`trial/` holds the first 12 photos from 14 December. v8 only reads them to clean up phones that went straight from v6 to v8.
