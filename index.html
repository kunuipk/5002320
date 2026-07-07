<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Web Camera - Teachable Machine</title>
    <link href="https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    <style>
        body {
            font-family: 'Sarabun', sans-serif;
            background-color: #f0f2f5;
            margin: 0;
            padding: 200px 0 0 0; /* เว้นพื้นที่ด้านบน */
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
        }
        .container {
            background-color: #ffffff;
            padding: 30px;
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
            text-align: center;
            max-width: 500px;
            width: 90%;
        }
        h1 {
            color: #1a73e8;
            margin-bottom: 5px;
            font-size: 24px;
        }
        p.subtitle {
            color: #5f6368;
            margin-bottom: 25px;
            font-size: 14px;
        }
        #webcam-container {
            margin: 20px auto;
            border-radius: 12px;
            overflow: hidden;
            background-color: #202124;
            width: 320px;
            height: 320px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: inset 0 0 10px rgba(0,0,0,0.5);
        }
        #webcam-container canvas {
            width: 100% !important;
            height: 100% !important;
            transform: rotateY(180deg); /* พลิกกระจกเงาเพื่อให้ใช้งานง่าย */
        }
        .btn-start {
            background-color: #1a73e8;
            color: white;
            border: none;
            padding: 12px 30px;
            font-size: 16px;
            font-weight: 600;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 2px 5px rgba(26, 115, 232, 0.3);
        }
        .btn-start:hover {
            background-color: #1557b0;
            box-shadow: 0 4px 10px rgba(26, 115, 232, 0.4);
        }
        .btn-start i {
            margin-right: 8px;
        }
        #label-container {
            margin-top: 25px;
            text-align: left;
        }
        .prediction-bar {
            margin-bottom: 12px;
        }
        .bar-label {
            display: flex;
            justify-content: space-between;
            font-size: 14px;
            font-weight: 600;
            color: #3c4043;
            margin-bottom: 5px;
        }
        .bar-bg {
            background-color: #e8eaed;
            border-radius: 8px;
            height: 16px;
            overflow: hidden;
        }
        .bar-fill {
            background-color: #34a853;
            height: 100%;
            width: 0%;
            transition: width 0.1s ease;
            border-radius: 8px;
        }
    </style>
</head>
<body>

<div class="container">
    <h1><i class="fa-solid fa-brain"></i> ระบบตรวจจับอัจฉริยะ</h1>
    <p class="subtitle">Teachable Machine AI Web Application</p>
    
    <button class="btn-start" type="button" onclick="init()">
        <i class="fa-solid fa-video"></i> เริ่มเปิดกล้องและโมเดล
    </button>

    <div id="webcam-container">
        <span style="color: #80868b;"><i class="fa-solid fa-camera fa-2x"></i></span>
    </div>

    <div id="label-container"></div>
</div>

<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest/dist/tf.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@latest/dist/teachablemachine-image.min.js"></script>

<script type="text/javascript">
    // 🔗 วางลิงก์โมเดลของคุณที่ได้จาก Teachable Machine ตรงนี้
    const URL = "https://teachablemachine.withgoogle.com/models/YOUR_MODEL_ID/"; 

    let model, webcam, labelContainer, maxLabels;

    // ฟังก์ชันเริ่มต้นโหลดโมเดลและเปิดกล้อง
    async function init() {
        const modelURL = URL + "model.json";
        const metadataURL = URL + "metadata.json";

        // ซ่อนไอคอนกล้องเดิมใน container
        document.getElementById("webcam-container").innerHTML = "";

        // โหลดโมเดล AI
        model = await tmImage.load(modelURL, metadataURL);
        maxLabels = model.getTotalClasses();

        // ตั้งค่าเว็บแคม (กว้าง 200, สูง 200, เปิดใช้งานโหมดพลิกด้านหลังถ้ามี)
        const flip = true; 
        webcam = new tmImage.Webcam(320, 320, flip); 
        await webcam.setup(); // ขออนุญาตเข้าถึงกล้อง
        await webcam.play();
        window.requestAnimationFrame(loop);

        // นำ Element กล้องไปใส่ใน HTML
        document.getElementById("webcam-container").appendChild(webcam.canvas);
        
        // สร้างหน้าต่างแสดงเปอร์เซ็นต์ผลลัพธ์ตามจำนวนคลาส (Class) ที่เทรนไว้
        labelContainer = document.getElementById("label-container");
        labelContainer.innerHTML = ""; // เคลียร์ค่าเก่า
        for (let i = 0; i < maxLabels; i++) {
            // สร้างโครงสร้าง ProgressBar สำหรับแต่ละคลาส
            labelContainer.innerHTML += `
                <div class="prediction-bar">
                    <div class="bar-label">
                        <span class="class-name">กำลังโหลด...</span>
                        <span class="class-percent">0%</span>
                    </div>
                    <div class="bar-bg">
                        <div class="bar-fill" id="bar-${i}"></div>
                    </div>
                </div>
            `;
        }
    }

    // ฟังก์ชันลูปเพื่อให้กล้องอัปเดตเฟรมเรื่อยๆ
    async function loop() {
        webcam.update(); // อัปเดตเฟรมจากเว็บแคม
        await predict();
        window.requestAnimationFrame(loop);
    }

    // ฟังก์ชันทำนายสิ่งภาพที่เห็นในกล้องด้วยโมเดล AI
    async function predict() {
        const prediction = await model.predict(webcam.canvas);
        
        for (let i = 0; i < maxLabels; i++) {
            const className = prediction[i].className;
            const probability = (prediction[i].probability * 100).toFixed(0); // แปลงเป็น % เลขกลมๆ

            // อัปเดตข้อความชื่อคลาสและเปอร์เซ็นต์
            const barContainer = labelContainer.children[i];
            barContainer.querySelector('.class-name').innerText = className;
            barContainer.querySelector('.class-percent').innerText = probability + "%";
            
            // อัปเดตความยาวของแถบสีตามค่าความแม่นยำ
            const barFill = document.getElementById(`bar-${i}`);
            barFill.style.width = probability + "%";
            
            // เปลี่ยนสีแถบตามความมั่นใจ (ถ้าเกิน 70% จะเป็นสีเขียว ถ้าต่ำกว่าจะเป็นสีส้ม)
            if (probability > 70) {
                barFill.style.backgroundColor = "#34a853"; // สีเขียว
            } else if (probability > 30) {
                barFill.style.backgroundColor = "#fbbc05"; // สีเหลือง/ส้ม
            } else {
                barFill.style.backgroundColor = "#ea4335"; // สีแดง
            }
        }
    }
</script>

</body>
</html>
