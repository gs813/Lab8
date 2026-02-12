# lab8

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

📱 Material Widgets Lab (Flutter)

โปรเจคนี้เป็นตัวอย่างการใช้งาน Material Widgets ใน Flutter (Material 3)
โดยแบ่งการแสดงผลออกเป็นหมวดหมู่ต่าง ๆ ผ่านระบบ Navigation

<img width="428" height="883" alt="image" src="https://github.com/user-attachments/assets/e8c4ae2d-50cc-40cc-9bb8-d470bf1df08c" />

🔹 โครงสร้างหลัก

ใช้ MaterialApp
เปิดใช้งาน Material 3
กำหนด routes สำหรับเปลี่ยนหน้า
ใช้ pageWrapper() เป็น Layout กลางของทุกหน้า

🔹 หน้าที่มีในแอป

1️⃣ Actions

แสดงปุ่มต่าง ๆ เช่น
ElevatedButton
TextButton
IconButton
พร้อมแสดง SnackBar เมื่อกดปุ่ม

2️⃣ Communication

แสดง AlertDialog
แสดง SnackBar

3️⃣ Containment

Card
ExpansionTile

4️⃣ Navigation

ใช้ Navigator.push()
ใช้ Navigator.pushNamed()
กลับหน้าด้วย Navigator.pop()

5️⃣ Selection

Checkbox
Switch
Radio
ใช้ StatefulWidget และ setState() ในการจัดการค่า

6️⃣ Text Input

TextField
TextEditingController
แสดงผลข้อความที่ผู้ใช้กรอก

🎯 สรุป

โปรเจคนี้สาธิตการใช้ Material Widgets พื้นฐานใน Flutter
ครอบคลุมการสร้าง UI, การโต้ตอบกับผู้ใช้, การนำทางระหว่างหน้า และการจัดการข้อมูลแบบ Stateful
