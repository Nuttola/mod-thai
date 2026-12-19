---
title: 'TikTok อ่านแชท TTS'
summary: 'โปรแกรมอ่านแชท ของขวัญ และผู้ติดตามใน TikTok LIVE เป็นเสียงไทย เบา ไม่กินสเปก มี 5 ธีม'
game: 'TikTok LIVE'
status: ready
version: '1.1.0'
updated: 2026-12-19
popular: true
cover: '/img/mods/tiktok-chat-tts/cover.webp'
gallery:
  - '/img/mods/tiktok-chat-tts/01.webp'
  - '/img/mods/tiktok-chat-tts/02.webp'
  - '/img/mods/tiktok-chat-tts/03.webp'
  - '/img/mods/tiktok-chat-tts/04.webp'
  - '/img/mods/tiktok-chat-tts/05.webp'
video: ''
downloadUrl: 'https://www.mediafire.com/file/id987u7nad4zyma/TikTokTTS-v1.1.0.zip/file'   # ใส่ลิงก์ดาวน์โหลดตรงนี้
downloadNote: 'ไฟล์โปรแกรมเวอร์ชัน 1.1.0'
gameLinks: []
install:
  - 'แตกไฟล์ ZIP ไว้ที่ใดก็ได้ แล้วเปิดโปรแกรม TikTokTTS.exe'
  - 'ใส่ชื่อผู้ใช้ TikTok ของคุณ เลือกเสียง ความเร็ว และสิ่งที่ต้องการให้อ่าน (แชท ของขวัญ ผู้ติดตาม)'
  - 'กด "ทดสอบเสียง" หนึ่งครั้ง เพื่อให้โปรแกรมขึ้นในรายการแหล่งเสียงของ OBS / TikTok LIVE Studio'
  - 'OBS Studio: เพิ่มแหล่งข้อมูล Application Audio Output Capture แล้วเลือก Process เป็น TikTokTTS.exe'
  - 'TikTok LIVE Studio: ไปที่ Audio mixer > Add > Type: Application > Device: TikTokTTS.exe'
  - 'กด "เริ่มอ่านแชท" แล้วเริ่มไลฟ์ได้เลย'
requirements:
  - 'Windows10,Windows11'
  - 'OBS Studio หรือ TikTok LIVE Studio'
  - 'ไม่ต้องติดตั้ง Virtual Cable (ถ้า TikTok LIVE Studio ไม่มีตัวเลือก Application ให้ใช้ VB-Audio Virtual Cable แทน ดูวิธีในปุ่ม "คู่มือ" ในโปรแกรม)'
tags:
  - 'โปรแกรม'
  - 'TikTok LIVE'
  - 'TTS'
  - 'อ่านแชท'
---

## เกี่ยวกับโปรแกรมนี้

**TikTok อ่านแชท TTS** อ่านแชท ของขวัญ และผู้ติดตามในไลฟ์ TikTok เป็นเสียงไทย เบา ไม่กินสเปก เหมาะกับคนที่ไลฟ์เกมหรือทำคอนเทนต์แล้วอยากให้เสียงอ่านแชทช่วยโต้ตอบกับผู้ชม

## ฟีเจอร์

- อ่านแชท ของขวัญ และผู้ติดตามเป็นเสียงไทย เลือกเปิดปิดได้แต่ละอย่าง
- เลือกเสียงอ่าน ปรับความเร็วและความดังได้
- ตั้งจำนวนเพชรขั้นต่ำของของขวัญที่จะให้อ่าน (0 = อ่านทุกของขวัญ)
- ปุ่มทดสอบเสียง
- ธีม 5 แบบ: สว่าง แดงเลือดหมู มิดไนต์ นีออน และซากุระ
- มีคู่มือในโปรแกรม อธิบายวิธีต่อเสียงกับ OBS Studio และ TikTok LIVE Studio พร้อมวิธีสำรองผ่าน VB-Cable และหัวข้อแก้ปัญหา

## หมายเหตุ

อ่านรายละเอียดเพิ่มเติมและวิธีแก้ปัญหาได้ที่ปุ่ม "คู่มือ" ในโปรแกรม

ถ้า Windows SmartScreen หรือโปรแกรมป้องกันไวรัสเตือนตอนเปิดไฟล์ครั้งแรก ให้เลือก More info > Run anyway
