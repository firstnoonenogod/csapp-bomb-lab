# CS:APP Bomb Lab

นายกฤษกร สุทธิรักษ์ 6610501971

ทำบน GitHub Codespaces ใช้ `gdb ./bomb` แล้วตั้ง `break explode_bomb` ไว้ก่อนรัน กันระเบิดเวลาใส่ผิด ส่วนใหญ่ใช้ `disassemble` ดูโค้ด กับ `x/s`, `x/...` เปิดดูข้อมูลตาม address ที่เจอ คำตอบเก็บไว้ใน `ans.txt` แล้วรัน `./bomb ans.txt`

---

## Phase 1

```
(gdb) disassemble phase_1
   0x0000000000400ee4 <+4>:     mov    $0x402400,%esi
   0x0000000000400ee9 <+9>:     call   0x401338 <strings_not_equal>
   0x0000000000400eee <+14>:    test   %eax,%eax
   0x0000000000400ef0 <+16>:    je     0x400ef7 <phase_1+23>
   0x0000000000400ef2 <+18>:    call   0x40143a <explode_bomb>
(gdb) x/s 0x402400
0x402400:       "Border relations with Canada have never been better."
```

เอา input ไปเทียบกับสตริงที่ 0x402400 ด้วย `strings_not_equal` ถ้าตรงกันจะได้ 0 แล้วกระโดดข้าม explode_bomb เปิดดูด้วย `x/s` ก็ได้คำตอบเลย

**คำตอบ:** `Border relations with Canada have never been better.`

## Phase 2

```
(gdb) disassemble phase_2
   0x0000000000400f05 <+9>:     call   0x40145c <read_six_numbers>
   0x0000000000400f0a <+14>:    cmpl   $0x1,(%rsp)
   ...
   0x0000000000400f17 <+27>:    mov    -0x4(%rbx),%eax
   0x0000000000400f1a <+30>:    add    %eax,%eax
   0x0000000000400f1c <+32>:    cmp    %eax,(%rbx)
(gdb) x/s 0x4025c3
0x4025c3:       "%d %d %d %d %d %d"
```

รับเลข 6 ตัว ตัวแรกต้องเป็น 1 (`cmpl $0x1,(%rsp)`) จากนั้นในลูปเอาตัวก่อนหน้ามา `add %eax,%eax` คือคูณ 2 แล้วต้องเท่ากับตัวปัจจุบัน เลยได้ 1 2 4 8 16 32

ลองหยุดหลังอ่านเลขเสร็จเพื่อเช็คค่าบน stack

```
(gdb) break *0x400f0a
(gdb) run ans.txt
Breakpoint 2, 0x0000000000400f0a in phase_2 ()
(gdb) x/6wd $rsp
0x7fffffffd0f0: 1       2       4       8
0x7fffffffd100: 16      32
```

**คำตอบ:** `1 2 4 8 16 32`

## Phase 3

```
(gdb) disassemble phase_3
   0x0000000000400f6a <+39>:    cmpl   $0x7,0x8(%rsp)
   0x0000000000400f6f <+44>:    ja     0x400fad <phase_3+106>
   0x0000000000400f75 <+50>:    jmp    *0x402470(,%rax,8)
   0x0000000000400f7c <+57>:    mov    $0xcf,%eax
   ...
   0x0000000000400fbe <+123>:   cmp    0xc(%rsp),%eax
(gdb) x/s 0x4025cf
0x4025cf:       "%d %d"
(gdb) x/8gx 0x402470
0x402470:       0x0000000000400f7c      0x0000000000400fb9
0x402480:       0x0000000000400f83      0x0000000000400f8a
0x402490:       0x0000000000400f91      0x0000000000400f98
0x4024a0:       0x0000000000400f9f      0x0000000000400fa6
(gdb) print 0xcf
$1 = 207
```

รับเลข 2 ตัว ตัวแรกต้องไม่เกิน 7 แล้วใช้เป็น index ของ jump table (switch-case) ที่ 0x402470 ถ้าตัวแรกเป็น 0 จะไปที่ 0x400f7c ซึ่งตั้ง %eax = 0xcf = 207 แล้วเอาไปเทียบกับตัวที่สอง

**คำตอบ:** `0 207`

## Phase 4

```
(gdb) disassemble phase_4
   0x0000000000401029 <+29>:    cmp    $0x2,%eax
   0x000000000040102e <+34>:    cmpl   $0xe,0x8(%rsp)
   0x000000000040103a <+46>:    mov    $0xe,%edx
   0x000000000040103f <+51>:    mov    $0x0,%esi
   0x0000000000401044 <+56>:    mov    0x8(%rsp),%edi
   0x0000000000401048 <+60>:    call   0x400fce <func4>
   0x000000000040104d <+65>:    test   %eax,%eax
   0x000000000040104f <+67>:    jne    0x401058 <phase_4+76>
   0x0000000000401051 <+69>:    cmpl   $0x0,0xc(%rsp)
(gdb) disassemble func4
```

รับเลข 2 ตัว ตัวแรกต้องอยู่ในช่วง 0–14 แล้วเรียก `func4(x, 0, 14)` ซึ่งต้องคืนค่า 0 ส่วนตัวที่สองต้องเป็น 0

func4 เป็น recursive คล้าย binary search เริ่มจาก mid = (0+14)/2 = 7 ถ้า mid > x จะไปทางซ้าย (คืน 2*ผล) ถ้า mid < x จะไปทางขวา (คืน 2*ผล+1) และถ้าเท่ากันจะคืน 0 ใส่ x = 7 ก็เจอตั้งแต่รอบแรกได้ 0 เลย

ตอนรันจริง func4 return กลับมาที่ phase_4 แล้ว continue ผ่านไปโดยไม่โดน explode_bomb

```
Breakpoint 4, 0x0000000000400fce in func4 ()
(gdb) finish
Run till exit from #0  0x0000000000400fce in func4 ()
0x000000000040104d in phase_4 ()
(gdb) continue
So you got that one.  Try this one.
```

**คำตอบ:** `7 0`

## Phase 5

```
(gdb) disassemble phase_5
   0x000000000040107a <+24>:    call   0x40131b <string_length>
   0x000000000040107f <+29>:    cmp    $0x6,%eax
   0x0000000000401096 <+52>:    and    $0xf,%edx
   0x0000000000401099 <+55>:    movzbl 0x4024b0(%rdx),%edx
   0x00000000004010b3 <+81>:    mov    $0x40245e,%esi
   0x00000000004010bd <+91>:    call   0x401338 <strings_not_equal>
(gdb) x/s 0x4024b0
0x4024b0 <array.3449>:  "maduiersnfotvbylSo you think you can stop the bomb with ctrl-c, do you?"
(gdb) x/s 0x40245e
0x40245e:       "flyers"
```

ต้องใส่ 6 ตัวอักษร แต่ละตัวเอาแค่ 4 บิตล่าง (`and $0xf`) ไปเป็น index ของ "maduiersnfotvbyl" แล้วผลต้องออกมาเป็น "flyers"

ตำแหน่งในตาราง: f=9, l=15, y=14, e=5, r=6, s=7 เลยหาตัวอักษรที่ 4 บิตล่างเป็นเลขพวกนี้ ได้ i(0x69) o(0x6f) n(0x6e) e(0x65) f(0x66) g(0x67)

**คำตอบ:** `ionefg`

## Phase 6

```
(gdb) disassemble phase_6
   0x000000000040111b <+39>:    sub    $0x1,%eax
   0x000000000040111e <+42>:    cmp    $0x5,%eax
   ...
   0x000000000040115b <+103>:   mov    $0x7,%ecx
   0x0000000000401160 <+108>:   mov    %ecx,%edx
   0x0000000000401162 <+110>:   sub    (%rax),%edx
   ...
   0x0000000000401183 <+143>:   mov    $0x6032d0,%edx
   ...
   0x00000000004011e5 <+241>:   cmp    %eax,(%rbx)
   0x00000000004011e7 <+243>:   jge    0x4011ee <phase_6+250>
(gdb) x/24wd 0x6032d0
0x6032d0 <node1>:       332     1       6304480 0
0x6032e0 <node2>:       168     2       6304496 0
0x6032f0 <node3>:       924     3       6304512 0
0x603300 <node4>:       691     4       6304528 0
0x603310 <node5>:       477     5       6304544 0
0x603320 <node6>:       443     6       0       0
```

ด่านนี้ยาวสุด สรุปได้ว่า
- เลข 6 ตัวต้องเป็น 1–6 และห้ามซ้ำ
- แต่ละตัวถูกแปลงเป็น 7 - x
- เอาค่าที่แปลงแล้วไปเลือก node ใน linked list ที่ 0x6032d0 มาเรียงต่อกันใหม่
- สุดท้ายเช็คว่าค่าของ node ต้องเรียงจากมากไปน้อย (`cmp` + `jge`)

ค่า node: 924(node3) > 691(node4) > 477(node5) > 443(node6) > 332(node1) > 168(node2) ลำดับที่ต้องการคือ 3 4 5 6 1 2 แต่เพราะโดน 7 - x ก่อน เลยต้องใส่ 4 3 2 1 6 5

**คำตอบ:** `4 3 2 1 6 5`

---

## ผลการทดสอบ

```
$ ./bomb ans.txt
Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Congratulations! You've defused the bomb!
```
