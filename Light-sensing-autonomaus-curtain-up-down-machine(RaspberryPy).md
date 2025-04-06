https://blog.naver.com/tiled12/221791735227

![image](https://github.com/user-attachments/assets/ebab27b0-bdec-4b01-a629-893e434bf2fe)

![image](https://github.com/user-attachments/assets/561eaa58-1f69-4eba-aad5-0025a3a7d492)

sudo i2cdetect -y 1

-y는 "yes"의 약자로, 사용자에게 확인 메시지를 묻지 않고 바로 실행하겠다는 의미예요.
즉, i2cdetect 명령어에서 "정말 계속할까요?" 같은 질문 없이 자동으로 진행되도록 해 줘요.



1. 디렉터리 만들기 (예: pcf8591_test)

mkdir pcf8591_test
cd pcf8591_test

2. 파이썬 코드 파일 만들기 (예: light_servo.py)

nano light_servo.py

    이후 nano 편집기에서 코드 입력하고

    저장은 Ctrl + O, 종료는 Ctrl + X

다 만들면 python3 light_servo.py로 실행하면 돼요!


<h3 data-start="24" data-end="38" class="">✅ 정리해드릴게요:</h3>
<ul data-start="40" data-end="135">
<li data-start="40" data-end="74" class="">
<p data-start="42" data-end="74" class=""><code data-start="42" data-end="48">0x48</code>: <strong data-start="50" data-end="74">PCF8591 전체 칩의 I2C 주소</strong></p>
</li>
<li data-start="75" data-end="135" class="">
<p data-start="77" data-end="135" class=""><code data-start="77" data-end="83">0x40</code>: **"명령어 코드"**로, <strong data-start="100" data-end="116">AIN0 채널에서 읽기</strong>를 지정하는 <strong data-start="123" data-end="133">제어 바이트</strong>예요</p>
</li>
</ul>
<hr data-start="137" data-end="140" class="">
<h3 data-start="142" data-end="156" class="">📌 자세히 보면:</h3>
<p data-start="157" data-end="200" class=""><code data-start="157" data-end="185">bus.write_byte(0x48, 0x40)</code>에서 <code data-start="188" data-end="194">0x40</code>의 의미는:</p>
<div class="overflow-x-auto contain-inline-size">
비트 | 설명
-- | --
01xxxxxx | 아날로그 입력 읽기 시작
x000 | AIN0 채널 선택

</div>
<p data-start="350" data-end="398" class="">즉, <strong data-start="353" data-end="388">0x40 = AIN0 채널에서 아날로그 입력을 시작해줘!</strong> 라는 명령이에요.</p>
<hr data-start="400" data-end="403" class="">
<h3 data-start="405" data-end="412" class="">결론:</h3>
<ul data-start="413" data-end="511" data-is-last-node="" data-is-only-node="">
<li data-start="413" data-end="445" class="">
<p data-start="415" data-end="445" class=""><code data-start="415" data-end="421">0x48</code>: I2C 장치 주소 (PCF8591 고정)</p>
</li>
<li data-start="446" data-end="511" class="">
<p data-start="448" data-end="511" class=""><code data-start="448" data-end="454">0x40</code>: AIN0 채널 선택을 의미하는 <strong data-start="473" data-end="483">명령 바이트</strong><br data-start="483" data-end="486">
→ 주소가 아니라 <strong data-start="496" data-end="508">동작 지시 코드</strong>예요!</p></li></ul>



서보모터

![image](https://github.com/user-attachments/assets/3e98207b-f37a-495c-8fd4-e312647cf222)

