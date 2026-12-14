Investigating a NetSupport RAT Infection (Wireshark Lab)


What Happened? (Overview)

I was analyzing a network traffic capture (.pcap) after getting an alert about suspicious activity with IP 93.152.209.136 (suspected NetSupport RAT). When I checked the traffic in Wireshark, I found zero packets going to that IP. Instead of stopping there, I dug deeper into the traffic to see what was actually going on, and I found an active infection talking to a completely different C2 server.

Victim Machine Details

From the DHCP and Kerberos traffic, I gathered the details of the infected device:
• IP Address: 10.11.10.147
• MAC Address: 00:12:f0:e5:17:43
• Computer Name: DESKTOP-50MV13L
• User Account: edward.winslow (Domain: THELUCKYTURKEY.COM)

Step-by-Step Investigation

1. Checking the Alert IP: I filtered with ip.addr == 93.152.209.136 and got 0 results. This showed the alert IP wasn't accurate.
2. Finding the Suspicious Traffic: I filtered for http.request to see web activity. I noticed the machine connected to 96.62.224.200 and requested a suspicious file (/5555.mp4).
3. Spotting the C2 Server: Right after that, the machine started sending POST requests every 60 seconds to http://93.152.209.36/fakeurl.htm (Notice how the real IP ends in .36, not .136).
4. Confirming the Malware: I right-clicked the HTTP POST packet and chose Follow > HTTP Stream. Inside, I saw User-Agent: NetSupport Manager/1.3, which confirmed it was NetSupport RAT.
5. Finding the User: Finally, I filtered for kerberos.CNameString and checked the TGS-REP packet to find out who was logged in—it was edward.winslow.

Indicators of Compromise (IOCs)

• Malicious Download IP: 96.62.224.200 (http://96.62.224.200/5555.mp4)
• Real C2 Server: 93.152.209.36 (http://93.152.209.36/fakeurl.htm)
• Malware Signature: NetSupport Manager/1.3

What Needs to Be Done (Next Steps)

• Disconnect DESKTOP-50MV13L (10.11.10.147) from the network right away.
• Block both 93.152.209.36 and 96.62.224.200 on the firewall.
• Reset the password for edward.winslow and clean/reimage the infected PC.

تحليل ترافيك شبكة: اكتشاف إصابة بفيروس NetSupport RAT


ملخص اللي حصل

كنت بحلل ملف ترافيك شبكة (.pcap) على برنامج Wireshark بعد ما وصل تنبيه إن في جهاز بيتواصل مع عنوان مشبوه (93.152.209.136) تبع فيروس NetSupport RAT. لما عملت فلتر بالـ IP ده ملقيتش أي اتصال بيه خالص. بدل ما أقفل التذكرة، كملت تدوير في الترافيك عشان أعرف إيه اللي حصل فعلاً، واكتشفت إن الجهاز مصاب فعلاً بس بيتواصل مع سيرفر تاني مختلف.

بيانات الجهاز المصاب

من خلال ترافيك الـ DHCP والـ Kerberos قدرت أطلع بيانات الجهاز والموظف:
• الـ IP: 10.11.10.147
• الـ MAC Address: 00:12:f0:e5:17:43
• اسم الجهاز: DESKTOP-50MV13L
• حساب الموظف: edward.winslow (على دومين THELUCKYTURKEY.COM)

خطوات التحليل اللي عملتها

1. التأكد من التنبيه: عملت فلتر ip.addr == 93.152.209.136 والنتيجة طلعت 0، وده معناه إن العنوان اللي في التنبيه مش هو اللي الجهاز اتصل بيه.
2. تتبع طلبات الويب: عملت فلتر http.request عشان أشوف الروابط اللي فتحت، ولقيت الجهاز اتصل بـ 96.62.224.200 وحمل ملف غريب اسمه /5555.mp4.
3. اكتشاف سيرفر التحكم (C2): بعد التحميل مباشرة، الجهاز بدأ يبعت طلبات POST كل دقيقة بانتظام للرابط http://93.152.209.36/fakeurl.htm (السيرفر الحقيقي بينتهي بـ .36 مش .136).
4. تأكيد نوع الفيروس: فتحت محتوى الاتصال (Follow > HTTP Stream) ولقيت جواه NetSupport Manager/1.3، وده أكد إن الفيروس هو NetSupport RAT.
5. معرفة اسم الموظف: استخدمت فلتر kerberos.CNameString وفتحت تفاصيل TGS-REP ولقيت حساب الموظف edward.winslow.

مؤشرات الاختراق (IOCs)

• سيرفر تحميل الفيروس: 96.62.224.200 (http://96.62.224.200/5555.mp4)
• سيرفر التحكم الحقيقي: 93.152.209.36 (http://93.152.209.36/fakeurl.htm)

المفروض يتعمل إيه دلوقتي؟

• عزل جهاز DESKTOP-50MV13L عن الشبكة فوراً.
• حظر العناوين 93.152.209.36 و 96.62.224.200 على الفايروول.
• تغيير باسورد حساب edward.winslow وتنظيف الجهاز أو تنزيل نسخة ويندوز جديدة ليه.
