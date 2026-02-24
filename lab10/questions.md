# ❓ คำถามวัดความเข้าใจ - Lab10: Movie Database SPA

---

## 📚 เรื่อง 1: Fetch API และ HTTP Requests

1. ฟังก์ชัน `fetch()` ใช้ส่ง HTTP request ประเภทไหนเป็นค่าเริ่มต้น
   : get
2. เหตุใดจึงต้องใช้ `.json()` หลังจาก `fetch()` แม้ว่า response ส่งกลับมาแล้ว
   :เพื่อแปลง response เป็น JavaScript object
3. API response ของ OMDB มี Error handling อย่างไร (ให้ยกตัวอย่างจากโค้ด)
   :ตรวจ Response === "False" แล้ว throw error
4. ถ้า API key ผิด จะได้ข้อมูลเป็นอะไร และควรตรวจสอบอย่างไร
   error ,เช็ค Response
5. ฟังก์ชัน `API.getMovies()` ดึงข้อมูลภาพยนตร์กี่เรื่อง และค้นหาคำว่าอะไร
   : 5เรื่อง ,คำว่า "movie"
6. ความแตกต่างระหว่าง `API.getMovies()` กับ `API.searchMovies()` คืออะไร
   : getMovies() ดึงค่าตั้งต้น / searchMovies() ค้นหาตาม query
7. ฟังก์ชัน `API.getMovieById()` ใช้พารามิเตอร์อะไรในการค้นหาภาพยนตร์เรื่องเดี่ยว
   : ใช้ imdbID
8. ทำไม OMDB search response ไม่มี rating แต่ detail response
   : search ให้ข้อมูลสั้น / detail ให้ข้อมูลเต็ม
9. URL ของ OMDB API ในโค้ดชี้ไปยังเซิร์ฟเวอร์ไหน (ให้ดูจาก `BASE_URL`)
   : https://www.omdbapi.com/
10. ฟังก์ชัน `API.searchMovies()` จะส่งอะไรกลับมา ถ้า `query` เป็นว่างหรือ
    : return [] (ไม่เรียก API)

---

## 🎨 เรื่อง 2: SPA และ Hash-based Routing

1. SPA ย่อมาจากคำอะไร และมีข้อดีอย่างไรกว่า Traditional Web
   :Single Page Application โหลดครั้งเดียว เปลี่ยนเฉพาะ content
2. Hash-based routing เมื่อเปลี่ยน URL hash จะทำให้ browser reload หน้าหรือไม่
   : ไม่
3. Route `#/movie/:id` ใช้ตัวแปร `:id` ประเภทอะไร (ยกตัวอย่าง imdbID จริง)
   :String เช่น tt1375666
4. ฟังก์ชัน `navigate()` จะถูกเรียกใช้ เมื่อเกิดเหตุการณ์ใดสองครั้ง
   : ตอน load และ hashchange
5. คำสั่ง `hash.slice(2)` ทำไมถึงต้องตัด 2 ตัวอักษร (ตัดอะไรออก)
   : #
6. ในโค้ด router ถ้า path มีค่าเป็น `#/movie/tt1375666` จะถูก split เป็น parts อะไรบ้าง
   :["movie", "tt1375666"]
7. โค้ดที่จะแสดงใน `appDiv.innerHTML` มาจาก switch case กี่กรณี และมีกรณีไหนบ้าง
   : 4 กรณี: home, movies, movie detail, search
8. ฟังก์ชัน `updateNavigation()` ทำหน้าที่อะไร (ให้อธิบายการเปลี่ยนแปลง CSS class)
   : เพิ่ม/ลบ class active ที่ nav link
9. ถ้า user ไปที่ route ที่ไม่มีใน switch case จะแสดงอะไร
   :หน้า NotFound
10. Event listener `hashchange` จะถูก trigger เมื่อ URL เปลี่ยนเป็น `#/movies` หรือไม่
    :ใช่

---

## 💾 เรื่อง 3: API Caching และ Performance

1. วัตถุประสงค์ของ `API.cache` object คืออะไร
   :เก็บข้อมูล ลด API call
2. ฟังก์ชัน `getMovies()` จะตรวจสอบ cache ก่อนหรือหลังจาก fetch
   :ก่อน fetch
3. Cache key สำหรับภาพยนตร์ คืออะไร (ดูจาก `this.cache.movies`)
   :คำค้นหา (เช่น "movie")
4. ถ้าภาพยนตร์มีข้อมูลใหม่ออกมา cache เก่าจะลบออกอัตโนมัติหรือไม่
   :ไม่
5. ประโยชน์ของการใช้ cache คืออะไร (ยกเหตุผล 2 ประการ)
   :เร็วขึ้น และ ลด request
6. ปัญหาเมื่อใช้ cache คืออะไร และแก้ไขอย่างไร
   :ข้อมูลเก่า แก้ไขโดย reset cache
7. Cache ของ movie detail เก็บด้วย key ไหน (imdbID หรือ title)
   :imdbID
8. ถ้า user ค้นหา "Inception" สองครั้ง จะใช้ API
   : ไม่ใช่ ใช้ cache
9. การรีเซ็ต cache ทำได้อย่างไร (ถ้าต้องการข้อมูลใหม่)
   :set cache เป็น {} ใหม่
10. Cache มีพื้นที่เก็บข้อมูลจำกัดหรือไม่ ควรมี strategy สำหรับการลบหรือไม่
    :จำกัด และควรมีstrategyสำหรับการลบ

---

## 🔗 เรื่อง 4: CORS และ Cross-Origin Requests

1. CORS ย่อมาจากคำอะไร และเหตุใดจึงมี CORS policy
   :Cross-Origin Resource Sharing มีเพื่อความปลอดภัย
2. Browser จะบล็อก request ข้ามโดเมน (cross-origin) ด้วยเหตุผลใด
   :ป้องกันเว็บเถื่อน
3. OMDB API รองรับ CORS หรือไม่ ยกหลักฐานจากการทำงาน
   :รองรับ
4. ความแตกต่างระหว่าง same-origin และ cross-origin request คืออะไร
   :same-origin = โดเมนเดียว ส่วน cross-origin = ต่างโดเมน
5. เมื่อเกิด CORS error ข้อความจะเป็นแบบไหน (ยกตัวอย่าง)
   :Blocked by CORS policy
6. Server ต้องส่ง HTTP header ไหนเพื่ออนุญาต CORS request
   :Access-Control-Allow-Origin
7. `fetch()` API จะส่ง CORS preflight request (OPTIONS) เมื่อไร
   :เมื่อมี custom header / method ไม่ปกติ
8. API key ใน URL ของ OMDB API มีประโยชน์ต่อ CORS policy หรือไม่
   :ไม่มี
9. ถ้า API ไม่รองรับ CORS จะใช้วิธีแก้ไขไหน (JSONP, Proxy, etc.)
   :ใช้ Proxy หรือ JSONP แทน
10. CORS error ส่งผลต่อการแสดงผลหน้าเว็บหรือไม่ (Network tab vs Console)
    :มีผล

---

## 🎯 เรื่อง 5: DOM Manipulation และ Events

1. Element `#app` ใช้เก็บอะไร และทำไมถึงเลือก `innerHTML` แทน `textContent`
   :เก็บ view หลัก, เลือก innerHTML เพราะใช้ render HTML
2. Event listener `click` ที่ใช้ใน movie card ทำหน้าที่อะไร (ดูจาก `onclick`)
   :เปลี่ยน route ไปหน้า detail
3. Movie card ใช้ onclick attribute แทน addEventListener ทำไม
   :เขียนง่าย ไม่ต้อง bind ซ้ำ
4. ฟังก์ชัน `handleSearch()` จะถูกเรียกใช้เมื่อเกิดเหตุการณ์ใด
   :ตอน keyup
5. ฟังก์ชัน `handleSearch()` จำเป็นต้องเรียก `Views.loading()` ทำไม
   :เพื่อแสดงหน้า load ตอนที่กำลังรอข้อมูล
6. การแสดงรูปภาพในการ์ด ถ้าไม่มี poster จะแสดงอะไรแทน
   :ใช้ placeholder
7. Placeholder URL `via.placeholder.com` ใช้ทำไม
   :แสดงรูปแทน
8. Navigation link ที่มี class `active` จะถูกเลือกด้วย CSS rule ไหน
   :.nav a.active
9. Search results จะแสดงใน element ไหน (ยกตัวอย่าง ID)
   :#app
10. ฟังก์ชัน `updateNavigation()` จะอัปเดต class ให้ element ไหนบ้าง
    :nav links ทั้งหมด

---

## ⏳ เรื่อง 6: Async/Await และ Promise

1. `async function` คืออะไร และมีข้อดีกว่า `.then()` หรือไม่
   :ฟังก์ชัน async อ่านง่ายกว่า
2. Keyword `await` จะทำให้โปรแกรมทำอะไร (halts execution หรือไม่)
   :รอ promise (ไม่ block ทั้งโปรแกรม)
3. ฟังก์ชัน `API.getMovies()` เรียกใช้ `async` ทำไม
   : รอfetch
4. ฟังก์ชัน `navigate()` ใช้ `async` และ `await` อย่างไร
   :await API ก่อน render
5. Try-catch block ใน `API.getMovies()` จะจับ error ประเภทไหน
   :network / API error
6. ถ้า `await fetch()` fail จะเกิดอะไร (ให้อธิบาย error handling)
   :เข้า catch
7. Promise chain (`.then().catch()`) ส่วนไหนเหมือน async/await
   :การจัดการ success/error
8. Callback function `handleSearch()` ข้างใน `onkeyup` เป็น promise หรือไม่
   : ไม่
9. ฟังก์ชัน `navigate()` await ทั้ง `getMovies()`, `getMovieById()`, `searchMovies()` ทำไม
   :เพื่อให้ได้ข้อมูลก่อนแสดงผล
10. ถ้า API response ช้า user จะเห็นอะไรขณะรอ (ให้อธิบายจาก Views.loading())
    :เห็น ⏳ Loading...

---

## 🛠️ เรื่อง 7: Data Transformation และ Formatting

1. OMDB API response ของ search มี fields ไหนบ้าง (ยกตัวอย่าง 3 fields)
   :Title, Year, imdbID
2. ฟังก์ชัน `.slice(0, 5)` ใน `getMovies()` ทำอะไร
   :เลือก 5 รายการแรก
3. เหตุใดจึงต้อง `.map()` OMDB format มาเป็น format ของเรา
   :ทำให้ข้อมูลสม่ำเสมอและใช้งานง่ายขึ้นใน views
4. Rating ในการ์ด 0 ทำไม แต่ detail page แสดง 8.8 (ให้อธิบายจากข้อมูล OMDB)
   :Search response ของ OMDB ไม่มี imdbRating แต่ detail response มีข้อมูล rating ครบ
5. `parseInt(movie.Year)` และ `parseFloat(data.imdbRating)` ทำหน้าที่อะไร
   :แปลงค่าจาก string เป็นตัวเลขเพื่อให้สามารถนำไปคำนวณหรือจัดรูปแบบได้ถูกต้อง
6. Poster image ที่ "N/A" จะถูกแทนที่ด้วยอะไร
   :แทนที่ด้วย placeholder image เพื่อไม่ให้ UI แตกหรือแสดงรูปว่าง
7. Movie object ของเรามี fields ไหนบ้าง (ยกตัวอย่างอย่างน้อย 5 fields)
   :id, title, year, poster, rating
8. IMDb ID ที่ใช้คือ imdbID หรือเป็นตัวเลขอื่น
   :ใช้ imdbID ซึ่งเป็น string เช่น tt1375666 ไม่ใช่ตัวเลขธรรมดา
9. Genre และ Actors จะปรากฏที่หน้าไหนในแอป (detail page หรือ list page)
   :แสดงเฉพาะหน้า Movie Detail เพราะเป็นข้อมูลเชิงลึก
10. Plot ใน API response จะแสดงใน UI ที่ไหน (ให้อธิบายตำแหน่ง)
    :แสดงในหน้า detail ใต้ข้อมูลหนัง เพื่ออธิบายเนื้อเรื่องโดยย่อ

---

## ✅ เรื่อง 8: Testing และ Debugging

1. Console.log ที่ใช้ใน main.js แสดงข้อมูลอะไร
   :ใช้ตรวจสอบว่าแอปเริ่มทำงานแล้ว และดู flow การทำงานเบื้องต้น
2. ถ้า movie ไม่โหลด ควรตรวจสอบจาก browser tools ที่ไหนอย่างไร
   :ตรวจ Console เพื่อดู error และ Network tab เพื่อดู API request
3. Network tab จะแสดง API request ที่ fail หรือ success ได้ยังไง
   :แสดงว่า request สำเร็จหรือไม่, status code, response data
4. Console error "API Error: ..." มาจากการตรวจสอบอะไร
   :มาจากการตรวจสอบ Response === "False" แล้ว throw error
5. ถ้า API key ผิด OMDB จะส่ง Response ที่เป็น "False" คืออะไร
   :API error message
6. `handleSearch()` ควรทดสอบด้วยการค้นหาคำไหนในแอป
   :"Inception"
7. Browser DevTools ส่วนไหนสำคัญสำหรับ debug async/await
   :Console + Network
8. ตรวจสอบความเร็ว API response (cache หรือ fetch) ทำไง
   :ดูว่า Network มี request ใหม่หรือไม่ หรือมี log จาก cache
9. การค้นหา "movie" ควรคืนภาพยนตร์กี่เรื่อง (ยกตัวอย่างสอง-สามเรื่อง)
   :ประมาณ 5 เรื่อง ตามที่ .slice(0,5) กำหนด
10. ถ้า search ไม่แสดงผลลัพธ์ ให้เช็ค API response ใน console ด้วยคำสั่งไหน
    :console.log(data) เพื่อดู response จาก API โดยตรง

---

## 📱 เรื่อง 9: CSS และ UI/UX

1. Movie card layout ใช้ CSS ตัวไหน (Grid หรือ Flexbox)
   :ใช้ CSS Grid เพื่อจัดการ์ดหลายคอลัมน์ได้ง่ายและ responsive
2. `grid-template-columns: repeat(auto-fill, minmax(300px, 1fr))` ทำอะไร
   :ให้การ์ดปรับจำนวนคอลัมน์อัตโนมัติตามขนาดหน้าจอ
3. Transition `transform 0.3s` ใน `.movie-card:hover` ทำอะไร
   :เพื่อให้ UI ดูลื่นและตอบสนองต่อผู้ใช้
4. Placeholder image URL ใช้เพื่อจุดประสงค์ใด
   :ป้องกัน layout พังเมื่อไม่มีรูปจาก API
5. Navigation link ที่ `active` จะมี background color มีสีไหน
   :เป็นโทนสีม่วง เพื่อบอกผู้ใช้ว่าตอนนี้อยู่หน้าไหน
6. Movie detail page แสดงภาพและข้อมูลในรูปแบบไหน (side-by-side หรือ top-bottom)
   :แบบ side-by-side (รูปด้านซ้าย ข้อมูลด้านขวา)
7. Loading state จะแสดง emoji อะไร และนี่สำคัญทำไม
   :บอกผู้ใช้ว่าแอปกำลังทำงาน ไม่ได้ค้าง
8. `box-shadow` ที่ใช้ใน movie detail poster ทำอะไร
   :เพิ่มมิติให้ภาพ ดูเด่นและแยกจากพื้นหลัง
9. Responsive design: ถ้า screen แคบ movie grid จะมีการ์ดกี่คอลัมน์
   :เหลือ 1 คอลัมน์อัตโนมัติ
10. Footer ของแอปจะแสดงองค์ประกอบไหนบ้าง
    :ชื่อแอป ปี และคำอธิบายสั้น ๆ

---

## 🔐 เรื่อง 10: Security และ Best Practices

1. API key ไว้ใน client-side code มีความเสี่ยงหรือไม่ เหตุใด
   :เสี่ยง ใครก็สามารถดู source code และนำ key ไปใช้ได้
2. วิธีแก้ไข security issue ของ API key คืออะไร
   :ควรเรียก API ผ่าน backend หรือเก็บ key ใน environment variable
3. OMDB API มีการจำกัด rate limit หรือไม่ (ฟรี account ได้กี่ requests)
   :มี โดยแบบฟรีจำกัดประมาณ 1,000 requests ต่อวัน
4. Error handling ควรมี try-catch หรือเพียง `.catch()` ก็พอ
   :ใช้ try-catch เพื่อจัดการ error ได้ชัดเจน
5. Input validation ของการค้นหา ควรตรวจสอบอะไรบ้าง
   :ตรวจค่าว่าง ความยาว และอักขระผิดปกติ
6. Script tag order ใน HTML มีความสำคัญ (api.js ก่อน main.js) ทำไม
   :ต้องโหลดไฟล์ที่เป็น dependency ก่อน ไม่งั้นจะเรียกใช้ไม่ได้
7. `console.error()` ใช้ในไหนบ้าง และควรแสดงให้ user เห็นหรือไม่
   :ไม่ควร แสดงเฉพาะ developer
8. Sensitive data (API key) ไม่ควรโปรแกรมใน source code แต่ดึงจากไหน
   :ฝั่ง server หรือไฟล์ .env
9. HTTPS จำเป็นสำหรับคำขอ OMDB API หรือไม่
   :จำเป็น เพื่อความปลอดภัยของข้อมูล
10. Browser security policy จะบล็อก request ไปยัง HTTP endpoint หรือไม่ (OMDB uses HTTPS)  
    :บล็อก ถ้าเว็บหลักเป็น HTTPS

---
