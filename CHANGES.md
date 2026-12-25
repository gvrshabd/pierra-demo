# Pierra demo: skin finder + clinic photos

Drop these files over the repo (index.html, img/, robots.txt are the whole site).

## New
- Photos are built into index.html, so they show even when the file is opened on its own (the img/ folder stays for the link preview image).
- Nothing is picked when the page opens. Each tile has a small tick circle; when the finder first scrolls into view, a tick runs across the tiles once to show they can be picked. The empty list shows faint placeholder rows until a concern is chosen, and the 1-2-3 steps light up as you go.
- **Skin finder** replaces the chip filter and the 22 treatment cards. Pick one or more concerns, tick treatments, see a running total, then "ส่งทางไลน์" opens LINE with the list already typed. Shows the message in English when the page is in English.
- "ดูบริการทั้งหมด 22 รายการ" shows every treatment at once.
- The floating bar now carries the picked treatments and total when the list is off screen (phone), with a Send on LINE button.
- **Inside the clinic** is a swipe carousel with arrow buttons and keyboard arrows. Each photo has a real description as alt text.

- **Reviews**: a "★★★★★ 5.0 · 260+ รีวิวบน Google" chip at the top of the page, a "รีวิว" link in the menu, and a "คนไข้ว่าอย่างไร" section after the finder: the 5.0 Google rating, Facebook's 98% recommend, one short patient quote, and the topics Google says reviews mention most (with counts). Figures as of Dec 2026, from Google Maps and Facebook.

## Fixed
- Thai loanword spelling to the Royal Institute form: ทรีทเม้นท์ -> ทรีตเมนต์, มาส์ก -> มาสก์, บิกินี่ -> บิกินี, ไมโครนีดลิ่ง -> ไมโครนีดลิง; เยอรมัน -> เยอรมนี (the country).
- Awkward word order: "เลเซอร์กระจ่างใสด้วยเครื่อง Diode รักแร้" -> "เลเซอร์รักแร้กระจ่างใสด้วยเครื่อง Diode"; "เมโส Bright (สะกิด)" -> "เมโส Bright แบบสะกิด"; "เลเซอร์จี้กระ ติ่งเนื้อ ด้วย CO2" -> "เลเซอร์ CO2 จี้กระ ติ่งเนื้อ"; 8 cc -> 8 ซีซี to match "1 ซีซี".
- Banner: "ทำเสนอคลินิก" -> "ทำขึ้นเพื่อเสนอคลินิก". Visit: "คลินิกอยู่ปากซอยบางแวก 30 ตรงข้ามอเมซอน" -> "ซอยบางแวก 30 ตรงข้ามคาเฟ่อเมซอน". Hours end with "น.".
- LINE messages start with "สวัสดีค่ะ/ครับ" instead of a bare "สวัสดี".
- The headline no longer splits "แพทย์ | ผิวหนัง" across lines.
- English: "The doctor takes care of every case herself" assumed the doctor's gender; now "the doctor sees every case personally".
- The doctor section is white so it doesn't merge with the pink finder band.

## Contact
- "นัดหมายได้ 3 ทาง" is now "ติดต่อเรา / Contact": LINE @pierraskincare (link), phone 084 451 8249 (tap to call), GoWabi with a "ซื้อคูปอง / Buy vouchers" link. Simple icons stand in for the LINE and GoWabi logos until we have the official logo files.

## Doctor
- Dr. Priya's photo (cropped from the clinic's own promo image, without its text) and name (คุณหมอปรียา) replace the "P" placeholders (head and shoulders in the round photo, top half in the doctor card).
- The diploma and Lifestyle Medicine lines are now in Thai in Thai mode: ประกาศนียบัตรด้านตจวิทยาและตจศัลยศาสตร์, ตจวิทยาควบคู่เวชศาสตร์วิถีชีวิต.
