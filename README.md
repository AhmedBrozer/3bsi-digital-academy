# 3bsi-digital-academy
نموذج تسجيل
[3bsi.html.html](https://github.com/user-attachments/files/24968709/3bsi.html.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>3bsi Digital Academy - Enrollment</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f5f5f5;
            padding: 20px;
            direction: ltr;
        }

        body.rtl {
            direction: rtl;
        }

        .lang-btn {
            position: fixed;
            top: 10px;
            right: 10px;
            background: #4267B2;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 20px;
            cursor: pointer;
            font-weight: bold;
            z-index: 100;
        }

        .container {
            max-width: 600px;
            margin: 0 auto;
            background: white;
            border-radius: 10px;
            padding: 30px;
            box-shadow: 0 2px 15px rgba(0,0,0,0.1);
        }

        h1 {
            color: #4267B2;
            text-align: center;
            margin-bottom: 10px;
        }

        .subtitle {
            text-align: center;
            color: #666;
            margin-bottom: 30px;
        }

        .info-box {
            background: #e3f2fd;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 20px;
            border-left: 4px solid #4267B2;
        }

        .info-box h3 {
            color: #4267B2;
            margin-bottom: 10px;
        }

        .info-box p {
            margin: 8px 0;
            line-height: 1.6;
        }

        .price {
            font-size: 1.5em;
            font-weight: bold;
            color: #4267B2;
        }

        .warning-box {
            background: #fff3cd;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            border-left: 4px solid #ffc107;
        }

        .warning-box p {
            color: #856404;
            font-weight: bold;
            margin: 5px 0;
        }

        .form-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            color: #333;
        }

        input[type="text"],
        input[type="email"],
        input[type="tel"] {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 6px;
            font-size: 1em;
        }

        input:focus {
            outline: none;
            border-color: #4267B2;
        }

        input[type="file"] {
            width: 100%;
            padding: 10px;
            border: 2px solid #ddd;
            border-radius: 6px;
        }

        .preview {
            margin-top: 10px;
            text-align: center;
        }

        .preview img {
            max-width: 100%;
            max-height: 250px;
            border-radius: 6px;
            border: 2px solid #ddd;
        }

        .buttons {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-top: 25px;
        }

        button {
            padding: 15px;
            font-size: 1em;
            font-weight: bold;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }

        .submit-btn {
            background: #4267B2;
            color: white;
        }

        .submit-btn:hover {
            background: #365899;
        }

        .reset-btn {
            background: #6c757d;
            color: white;
        }

        .reset-btn:hover {
            background: #5a6268;
        }

        .submit-btn:disabled {
            background: #ccc;
            cursor: not-allowed;
        }

        /* Modal Styles */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.8);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }

        .modal-content {
            max-width: 500px;
            background: white;
            border-radius: 10px;
            padding: 40px;
            text-align: center;
        }

        .modal-content h2 {
            color: #4267B2;
            margin-bottom: 20px;
        }

        .success-icon {
            font-size: 4em;
            margin-bottom: 20px;
        }

        .download-btn {
            background: #25D366;
            color: white;
            padding: 15px 30px;
            font-size: 1.1em;
            margin: 10px 0;
            width: 100%;
        }

        .download-btn:hover {
            background: #1da851;
        }

        .whatsapp-info {
            background: #fff3cd;
            padding: 15px;
            border-radius: 8px;
            margin: 20px 0;
        }

        .whatsapp-info p {
            color: #856404;
            font-weight: bold;
        }

        .whatsapp-number {
            font-size: 1.3em;
            color: #25D366;
        }

        .close-btn {
            background: #6c757d;
            color: white;
            padding: 12px 30px;
            margin-top: 10px;
        }

        @media (max-width: 600px) {
            .buttons {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <button class="lang-btn" onclick="toggleLang()">العربية / English</button>

    <div class="container">
        <h1>3bsi Digital Academy</h1>
        <p class="subtitle" data-en="Course Enrollment Form" data-ar="نموذج التسجيل في الدورة">Course Enrollment Form</p>

        <div class="info-box">
            <h3 data-en="💰 Course Prices" data-ar="💰 أسعار الدورة">💰 Course Prices</h3>
            <p><span data-en="Installment:" data-ar="التقسيط:">Installment:</span> <span class="price">200 EGP</span></p>
            <p><span data-en="Full Course:" data-ar="الدورة كاملة:">Full Course:</span> <span class="price">1500 EGP</span></p>
        </div>

        <div class="info-box">
            <h3 data-en="💳 Payment Methods" data-ar="💳 طرق الدفع">💳 Payment Methods</h3>
            <p><strong>InstaPay:</strong> 01558223131</p>
            <p><strong>Vodafone Cash:</strong> 01068072006</p>
        </div>

        <div class="warning-box">
            <p data-en="⚠️ Installment (200 EGP): NO REFUND" data-ar="⚠️ التقسيط (200 جنيه): لا يوجد استرداد">⚠️ Installment (200 EGP): NO REFUND</p>
            <p data-en="⚠️ Full Course (1500 EGP): Refund available only after viewing first 3 sections" 
               data-ar="⚠️ الدورة الكاملة (1500 جنيه): الاسترداد متاح فقط بعد مشاهدة أول 3 أقسام">
               ⚠️ Full Course (1500 EGP): Refund available only after viewing first 3 sections
            </p>
        </div>

        <form id="enrollForm">
            <div class="form-group">
                <label data-en="Full Name" data-ar="الاسم الكامل(By English)">Full Name(By English)</label>
                <input type="text" id="name" required>
            </div>

            <div class="form-group">
                <label data-en="Gmail Address" data-ar="عنوان Gmail">Gmail Address</label>
                <input type="email" id="email" required>
            </div>

            <div class="form-group">
                <label data-en="Phone Number" data-ar="رقم الهاتف">Phone Number</label>
                <input type="tel" id="phone" required>
            </div>

            <div class="form-group">
                <label data-en="Upload Payment Screenshot" data-ar="رفع صورة إيصال الدفع">Upload Payment Screenshot</label>
                <input type="file" id="screenshot" accept="image/*" required onchange="previewImg(this)">
                <div class="preview" id="preview"></div>
            </div>

            <div class="buttons">
                <button type="submit" class="submit-btn" id="submitBtn" data-en="Generate PDF" data-ar="إنشاء PDF">Generate PDF</button>
                <button type="reset" class="reset-btn" data-en="Reset" data-ar="إعادة تعيين">Reset</button>
            </div>
        </form>

        <div class="info-box" style="margin-top: 25px; background: #e8f5e9; border-left-color: #4caf50;">
            <p style="text-align: center; color: #2e7d32;">
                📱 <strong data-en="For more info, visit our Facebook:" data-ar="لمزيد من المعلومات، زر صفحتنا:">For more info, visit our Facebook:</strong>
                <br><a href="https://www.facebook.com/share/16LFxwzwRX/" target="_blank" style="color: #4267B2;">3bsi Digital Academy</a>
            </p>
        </div>
    </div>

    <!-- Modal -->
    <div class="modal" id="modal">
        <div class="modal-content">
            <div class="success-icon">✅</div>
            <h2 data-en="PDF Generated Successfully!" data-ar="تم إنشاء PDF بنجاح!">PDF Generated Successfully!</h2>
            <p data-en="Your enrollment PDF has been created and downloaded." data-ar="تم إنشاء وتنزيل ملف PDF الخاص بالتسجيل.">
                Your enrollment PDF has been created and downloaded.
            </p>
            
            <div class="whatsapp-info">
                <p data-en="📱 Send the PDF to WhatsApp:" data-ar="📱 أرسل ملف PDF على واتساب:">📱 Send the PDF to WhatsApp:</p>
                <p class="whatsapp-number">01092545695</p>
            </div>

            <button class="close-btn" onclick="closeModal()" data-en="Close" data-ar="إغلاق">Close</button>
        </div>
    </div>

    <script>
        let lang = 'en';
        let imageData = null;

        function toggleLang() {
            lang = lang === 'en' ? 'ar' : 'en';
            document.body.classList.toggle('rtl', lang === 'ar');
            document.querySelectorAll('[data-en]').forEach(el => {
                el.textContent = el.getAttribute('data-' + lang);
            });
        }

        function previewImg(input) {
            const preview = document.getElementById('preview');
            preview.innerHTML = '';
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    imageData = e.target.result;
                    preview.innerHTML = `<img src="${e.target.result}">`;
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        document.getElementById('enrollForm').addEventListener('submit', async function(e) {
            e.preventDefault();

            const submitBtn = document.getElementById('submitBtn');
            submitBtn.disabled = true;
            submitBtn.textContent = lang === 'en' ? 'Generating PDF...' : 'جاري إنشاء PDF...';

            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const phone = document.getElementById('phone').value;

            try {
                // Wait a moment to ensure jsPDF is loaded
                await new Promise(resolve => setTimeout(resolve, 100));

                const { jsPDF } = window.jspdf;
                const doc = new jsPDF();

                // Header
                doc.setFillColor(66, 103, 178);
                doc.rect(0, 0, 210, 40, 'F');
                
                doc.setTextColor(255, 255, 255);
                doc.setFontSize(24);
                doc.text('3bsi Digital Academy', 105, 20, { align: 'center' });
                
                doc.setFontSize(14);
                doc.text('Course Enrollment Form', 105, 30, { align: 'center' });

                // Student Information
                doc.setTextColor(0, 0, 0);
                doc.setFontSize(16);
                doc.setFont(undefined, 'bold');
                doc.text('Student Information', 20, 55);

                // Info boxes
                doc.setFillColor(227, 242, 253);
                doc.roundedRect(20, 60, 170, 15, 3, 3, 'F');
                doc.setFontSize(12);
                doc.setFont(undefined, 'bold');
                doc.setTextColor(66, 103, 178);
                doc.text('Name:', 25, 69);
                doc.setFont(undefined, 'normal');
                doc.setTextColor(0, 0, 0);
                doc.text(name, 60, 69);

                doc.setFillColor(227, 242, 253);
                doc.roundedRect(20, 78, 170, 15, 3, 3, 'F');
                doc.setFont(undefined, 'bold');
                doc.setTextColor(66, 103, 178);
                doc.text('Gmail:', 25, 87);
                doc.setFont(undefined, 'normal');
                doc.setTextColor(0, 0, 0);
                doc.text(email, 60, 87);

                doc.setFillColor(227, 242, 253);
                doc.roundedRect(20, 96, 170, 15, 3, 3, 'F');
                doc.setFont(undefined, 'bold');
                doc.setTextColor(66, 103, 178);
                doc.text('Phone:', 25, 105);
                doc.setFont(undefined, 'normal');
                doc.setTextColor(0, 0, 0);
                doc.text(phone, 60, 105);

                // Payment Screenshot
                doc.setFontSize(16);
                doc.setFont(undefined, 'bold');
                doc.text('Payment Screenshot', 20, 125);

                if (imageData) {
                    // Add image to PDF
                    const imgWidth = 170;
                    const imgHeight = 100;
                    doc.addImage(imageData, 'JPEG', 20, 130, imgWidth, imgHeight);
                }

                // Footer
                const footerY = imageData ? 240 : 145;
                doc.setFillColor(255, 243, 205);
                doc.roundedRect(20, footerY, 170, 35, 3, 3, 'F');
                
                doc.setFontSize(14);
                doc.setFont(undefined, 'bold');
                doc.setTextColor(133, 100, 4);
                doc.text('Send this PDF to WhatsApp:', 105, footerY + 12, { align: 'center' });
                
                doc.setFontSize(18);
                doc.setTextColor(37, 211, 102);
                doc.text('01092545695', 105, footerY + 25, { align: 'center' });

                // Save the PDF
                doc.save('3bsi_enrollment_' + name.replace(/\s+/g, '_') + '.pdf');

                // Show success modal
                document.getElementById('modal').style.display = 'flex';

            } catch (error) {
                alert('Error generating PDF: ' + error.message);
                console.error(error);
            } finally {
                submitBtn.disabled = false;
                submitBtn.textContent = lang === 'en' ? 'Generate PDF' : 'إنشاء PDF';
            }
        });

        document.getElementById('enrollForm').addEventListener('reset', function() {
            document.getElementById('preview').innerHTML = '';
            imageData = null;
        });

        function closeModal() {
            document.getElementById('modal').style.display = 'none';
            document.getElementById('enrollForm').reset();
            document.getElementById('preview').innerHTML = '';
            imageData = null;
        }
    </script>
</body>
</html>
