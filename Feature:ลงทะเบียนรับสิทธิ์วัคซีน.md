# Feature: ลงทะเบียนรับสิทธิ์วัคซีน
Feature ที่ผู้ใช้ต้องกรอกข้อมูลทั่วไป เช่น ชื่อ-นามสกุล และที่อยู่ เพื่อลงทะเบียนรับสิทธิ์วัคซีน

## Userflow
![Userflow](https://scontent.fbkk12-1.fna.fbcdn.net/v/t1.15752-9/278471096_668668930860328_6691703556088168497_n.png?_nc_cat=106&ccb=1-6&_nc_sid=ae9488&_nc_eui2=AeHJjXmeK_heoeS5uphlWzNPFARDoPjr6LAUBEOg-OvosFd-9ECC9pz-4Hb2sT-mctETelAq5pFedXtKrB1OO17e&_nc_ohc=mxJqiAaIwqsAX8yOv6V&_nc_ht=scontent.fbkk12-1.fna&oh=03_AVKjk3vs78sF9RkQ1MuJe6XpGo5yael6vez_ZvzJEGXzdw&oe=629F5659)
* Homepage หน้าที่จะให้ user เลือกศูนย์ฉีดวัคซีน และเข็มที่ต้องการ
* ลงทะเบียนรับสิทธิ์วัคซีน จะให้ user ใส่ข้อมูลต่างๆตามที่ฟอร์มกำหนด
* Confirm Page user ตรวจสอบข้อมูล ถ้าไม่ถูกก็สามารถกลับไปแก้ไขได้ 
* เลือกวันที่ฉีดวัคซีน user เลือกวัน เดือน ปี ที่ต้องการฉีดฉีดวัคซีน
* ลงทะเบียนสำเร็จ หน้านี้จะบอกว่าเราลงทะเบียนสำเร็จแล้ว

## Teachnical
* ### frontend
![frontend](https://scontent.fbkk13-1.fna.fbcdn.net/v/t1.15752-9/279203007_1166962160815103_9169102503856237542_n.png?_nc_cat=108&ccb=1-6&_nc_sid=ae9488&_nc_eui2=AeGKXhI_yESOBA8p8KBVDcc14hR1R6PBdRfiFHVHo8F1F0Cmj7dsYKd7dsqG4ZYhFWikk4PYLpn1hK5xNwbLIKnA&_nc_ohc=di_EEqfngqMAX8XD9Rc&_nc_ht=scontent.fbkk13-1.fna&oh=03_AVIZ4jU_E7kSJg4cozQKSqhexKNyqYoSWObRK5UKWAXsuw&oe=629E6441)

* ### backend
![Backend](https://scontent.fbkk12-2.fna.fbcdn.net/v/t1.15752-9/279447784_542349777459676_2986253115559047981_n.png?_nc_cat=105&ccb=1-6&_nc_sid=ae9488&_nc_eui2=AeG7UQ3F_JRyHhZgRU_JD_GqnAqs7_MBgHicCqzv8wGAeFDSixOlXizdm4xFugD8JgFcVzuEDv5V_lfMPkpfeQqu&_nc_ohc=mKIswyFvnLcAX8ajor0&_nc_ht=scontent.fbkk12-2.fna&oh=03_AVKQokXRItWFrwjbx7S-zrVR5cCHCWD1q6AosZDOeUpWhQ&oe=62A07A4B)

* ### database
![database](https://scontent.fbkk12-1.fna.fbcdn.net/v/t1.15752-9/279434604_575232980983051_8163237217894129320_n.png?_nc_cat=107&ccb=1-6&_nc_sid=ae9488&_nc_eui2=AeF7oFayvjN-3culyaZD199CplLaLboulUmmUtotui6VSajbtlOdvL47_4PlpfU21JfK_dt6jOXFu4k2GmCmvfGh&_nc_ohc=leXliw6hL9sAX_pEtmI&_nc_ht=scontent.fbkk12-1.fna&oh=03_AVKmvTLqkcLINCSy5iu1zloKo7VxVjXUqcw__9u_8S95rg&oe=62A1379F)

## Api Design

```
request
endpoint : user/register
body{
"uid" : 123xxxxxxxx00
}

Response Status 200 :
[
{
"name": "นาย พงศธร ภาคมฤค"
"vaccine" : "3"
"birthday" : "25-12-2000"
},
...
]
```

## Acceptance test
[acceptance test](https://docs.google.com/spreadsheets/d/19zOemHuRhSLYKft9PMcspGbiDX62GYyWOQnPag59K6k/edit#gid=0)

## Project management tool
[trello](https://trello.com/b/xo6kVuaH/project-management-tool)