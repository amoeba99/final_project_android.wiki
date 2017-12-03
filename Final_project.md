# ความสามารถของ App
1. สามารถLoginด้วยFacebookได้
2. สามารถLogoutได้
3. สามารถที่จะเลือกอ่านนิยายต่างๆที่มีอยู่ในฐานข้อมูลได้
4. เลือกตอนที่จะอ่านได้
5. สามารถที่จะให้คะแนนนิยายเรื่องต่างๆได้(จำเป็นต้องLogin)
6. สามารถที่จะแสดงความคิดเห็นผ่านFacebook commentได้(จำเป็นต้องLogin)
7. สามารถที่จะShareผลงานได้(จำเป็นต้องLogin)
# UI หน้าต่างๆใน App
หน้าแรก <br>
![หน้าแรกของApp](https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24131352_1525762124169753_2519043905258955263_n.jpg?oh=eb69df0ee5c6fdea9a5df27aa836e735&oe=5AD1394B)<br>

หน้าแสดงรายละเอียดนิยายแต่ละเรื่อง และเลือกตอนที่ต้องการ <br>
![หน้าแสดงรายละเอียดนิยาย และเลือกตอน(ยังไม่Login)](https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24232629_1525762090836423_817021965660952566_n.jpg?oh=3c957b369e37130d9154f747376f2d31&oe=5AD0CA22)

![หน้าแสดงรายละเอียดนิยาย และเลือกตอน(Login)](https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24174533_1525762087503090_9003627745829331470_n.jpg?oh=d2716abf021555cbc6a392941ff8eb3d&oe=5AD0256A)

![Facebook comment](https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24231805_1525762080836424_4036302242411845552_n.jpg?oh=d364da1475cfbc8dd2fb57d0b64dfdd2&oe=5A9A3502)

![Share ผลงาน](https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24129943_1525762084169757_6161115901559474038_n.jpg?oh=5f5bcd31869e800fe52ffe615cad36d8&oe=5A89B0B6)

หน้าเนื้อหานิยาย <br>
![เนื้อหานิยาย](https://scontent.fbkk5-4.fna.fbcdn.net/v/t1.0-9/24176716_1525762114169754_2182060908718109491_n.jpg?oh=1111cf0f338466666a2d2a2040652051&oe=5A8BD1D7)

# API ที่ใช้งาน
ใช้งานFirebase api เพื่อเก็บเป็นฐานข้อมูล
## Base : Url https://novelreader-99.firebaseio.com/

### การเรียกรายละเอียดของนิยาย
**Parameter**

GET<novel/Lsdjixzhs>

**Response**
```
{  
   "count":"1.0",
   "description":"เมื่อ “ซาโต้ คาซึมะ” เด็กเก็บตัวติดเกมเสียชีวิตกระทันหันเพราะอุบัติเหตุ เมื่อลืมตาขึ้นอีกครั้งก็เจอ “อควอ” หญิงสาวที่อ้างว่าเป็นเทพธิดา เธอถามคาซึมะว่าต้องการไปเกิดใหม่ที่โลกต้องการไปเกิดใหม่ที่โลกต่างมิติหรือไม่และบอกให้เลือกของวิเศษติดตัวไปด้วยหนึ่งอย่าง แต่ไปๆ มาๆ เด็กหนุ่มกลับเลือก “เทพธิดา” หรืออควอไปต่างโลกด้วยกันแทน…ชีวิต ณ โลกต่างมิติที่ตั้งใจว่าจะอยู่อย่างสงบสุข ถูกเทพธิดาทำให้ปั่นป่วนไม่เว้นวัน จนกระทั่งถูกกองทัพจอมปีศาจหมายหัว!? แล้วคืนวันอันทุกข์ระทมของคาซึมะ ในโลกต่างมิติจะเป็นเช่นไรต่อไป? ติดตามพร้อมกันในเล่ม",
   "img":"http://img1.ak.crunchyroll.com/i/spire3/a877788f50a141c82a300263e60710f51482736868_full.jpg",
   "name":"Konosuba",
   "totalscore":"10.0",
   "volume":[  
      null,
      {  
         "content":"A Wall Street friend just out of jail told him that prisons were filled with aspiring traders and about a system perfected there that yielded 100 percent annual returns; Bayou invested $5 million, losing most of it in a couple of weeks. Desperate, Israel turned to a father at his son’s private school, a cousin and friend to George W. Bush, for an investment pick—and not just any pick. “If you’re going to bring me a company,” he said, “make sure it’s going to go up tenfold, not just a few points.” At an investors’ meeting on the Isle of Man for the start-up the father had suggested, Israel’s CFO got wind of another company, Debit Direct, whose preposterous plan to compete with Western Union and MoneyGram wasn’t entirely clear, but whose pitchman, a six-foot-six venture capitalist named Jack O’Halloran, hugely impressed ­Israel—telling him he had acted in Superman, Dragnet, and King Kong, slept with Hollywood starlets, and fought George Foreman at Madison Square Garden. All of this was, improbably, true. O’Halloran also told Israel that he was the secret love child of a Gambino-family crime boss and that he was writing a firsthand account revealing the truth about the Kennedy assassination—that the president had been shot by his driver and the footage edited out of the Zapruder film by the CIA. Israel invested $2 million in Debit Direct, followed by $500,000 in O’Halloran’s book.  Worried about Israel’s emotional well-being, his new interior-decorator girlfriend suggested he talk to her psychic, who communicated with a Native American spirit named Silver Cloud. “Good things will happen in the next month or two,” the psychic told Israel. “A financial opportunity will present itself that could make a big change for you.” The psychic said that a man named Robert was going to enter Israel’s life and have a big impact. He couldn’t quite hear all that Silver Cloud was saying about Robert—the spirit’s voice was too faint. But Israel should be prepared.  Afterward, his girlfriend eagerly asked how the session had gone.  “It was a bunch of bullshit,” Israel said, rolling his eyes.",
         "title":"Konosuba1"
      },
      {  
         "content":"“There are paradigm shifts on Wall Street every ten years,” Israel told O’Halloran. “When I started, it was insider trading and soft-dollar scams. Then it became IPOs and the dot-com bubble. Now it is high-frequency trading. The banks are front-running the market like crazy. I’m trying to figure out what’s coming next.”  “There’s a technology I’ve heard about that might be good for your trading system,” O’Halloran said. “But the guy who knows about it is really secretive. I shouldn’t even be talking about him. He’s very deep into CIA black ops.”  O’Halloran said the man’s name was Robert Booth Nichols—a national-­security asset whom O’Halloran called a real-life Jason Bourne. “Bob is a keeper of the secrets of the world,” O’Halloran said. “That’s the only reason he is still alive.”  Later that night, Israel turned on his computer and typed the name “Robert Booth Nichols.” Hundreds of links appeared—Nichols seemed to be a kind of conspiracy-theory superstar. According to one manuscript Israel downloaded, Nichols was a CIA assassin, illegal-arms dealer, mob associate, and con man. He had been involved in virtually every nefarious covert plot carried out by the U.S. government for the past three decades, the book said: Iran-contra, the October “surprise,” MK Ultra. When the CIA dealt heroin to fund a war against Hezbollah, Nichols was supposedly there, and when three people were murdered on the Cabazon Indian Reservation, Nichols was there, too, developing biological weapons, a laser gun, and machine guns to arm Nicaraguan rebels.  But it was another story involving Nichols that captured Israel’s imagination. The manuscript described how, through front companies in the eighties, the CIA had covertly sold a computer program named PROMIS to banks and financial institutions like the Federal Reserve, then used a trapdoor in the program to secretly monitor financial transactions digitally. (Pieces of this story had been reported elsewhere, particularly after Inslaw, the company that had originally developed the program for use in the court system, sued the Department of Justice.)  “A lightbulb went off in my head,” Israel recalls. “If I had PROMIS, I could track the movement of money. I could see how the Fed operated. If money was going into semiconductors, then I could get there ahead of the market. The same for consumer goods or oil and gas. I would be at the ﬂux point. I would slay the market. I was going to make so much money it wouldn’t even be fun. It would be the ultimate inside trade.”",
         "title":"Konosuba2"
      },
      {  
         "content":"“Aren’t you part of this group?”  “This has nothing to do with them,” Israel said. “I’m here to talk about something different. PROMIS. The computer program.”  “Who are you?” Nichols asked once they’d slipped separately out of the meeting.  “I run a fund called Bayou,” Israel said. “I’m a trader.”  “Do you have $100 million in cash?”  It seemed to Israel that Nichols had tossed out the huge number as a way to brush him off. “I do,” he said.  “Do you have $150 million?” Nichols asked.  “Yes.”  “Do you have $200 million?”  “That’s pushing it,” Israel said.  “You should forget PROMIS,” Nichols said. “I know how to put your money to work.”  Nichols told Israel that the most powerful institutions of the modern world—the U.S. government, the U.N., the IMF—were all a front. “There is a secret government operating within the world’s government,” he said. “They run a secret trading program—the high-yield market. Only a few chosen people participate in the program. The returns are staggering. The proceeds are used to fund black operations, fight wars, pay off foreign governments, and conduct good works in the Third World. I don’t know if I can get you into the market. But I know people who can give you a shot.”  Nichols called the secret society the “Upperworld.” The large banks that were designated primary dealers by the Federal Reserve—Goldman Sachs, Deutsche Bank, Union Bank of Switzerland—also operated in the shadow market. The Federal Reserve was a private company, Nichols said, designed to hide the reality that the United States government was bankrupt. If Israel managed to gain entrée to the market, he could double his money in a matter of weeks.  Israel listened carefully, disbelief turning to excitement. Growing up, he had heard how the Israel family had cornered the market for cocoa not once but three times in the fifties and sixties. His family had been friends with the titans of Wall Street—Alan Greenspan, Larry Tisch, Sandy Weill—and he had seen the dealings of financial power brokers up close. But that didn’t make him skeptical of Nichols’s story; it made him credulous. “I knew Bob was right,” Israel told me. “I’d grown up watching how things were manipulated.” It made sense that there was a secret shadow market. He wanted in.",
         "title":"Konosuba3"
      }
   ]
}
```

### การเรียกข้อมูลการโหวตของUserคนนึง
**Parameter**

GET<users/1509398429139456/vote>

**Response**

```
{  
   "Kusuriya no Hitoritogo":"10",
   "Lsdjixzhs":"10",
   "SKjdslkfjfsj":"10",
   "mZXjhsjLzkx":"9",
   "sahdjkhjSKk":"4",
   "test":"5"
}
```

# Video Present
https://www.youtube.com/watch?v=dM9VekRQP90

# Link APK
https://drive.google.com/file/d/1QOnG7fILowb_99cv8fmqjfCcgD5xMfyM/view?usp=sharing

# ผลของชุดการทดสอบ
1. ทำ UI Test สามารถทดสอบได้่สมบูรณ์ดี แต่ต้องหน่วงเวลารอโหลดข้อมูลก่อนที่จะเริ่มกระบวนการต่างๆในหน้านั้น ไม่เช่นนั้นจะFail
![](https://scontent.fbkk1-2.fna.fbcdn.net/v/t31.0-8/24255012_1528682300544402_1412100175418683157_o.jpg?oh=453e24dfbdda052e2ed88e098e79a301&oe=5A99D3DE)
2. ทำ Unit Test เพื่อทดสอบการเรียกข้อมูลจาก Firebase
![](https://scontent.fbkk1-2.fna.fbcdn.net/v/t31.0-8/24302026_1528682303877735_5395271128436819369_o.jpg?oh=81d088318d0c92cf81a10263b7b6de69&oe=5A9A4901)