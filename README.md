<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <title>मेरा PDF कंप्रेसर</title>
    <script src="https://unpkg.com"></script>
    <style>
        body { font-family: Arial; text-align: center; margin-top: 50px; }
        .container { border: 2px dashed #ccc; padding: 20px; width: 300px; margin: auto; }
        button { background: #007bff; color: white; border: none; padding: 10px 20px; cursor: pointer; margin-top: 10px; }
    </style>
</head>
<body>

    <h2>PDF कंप्रेसर वेबसाइट</h2>
    <div class="container">
        <input type="file" id="upload" accept=".pdf">
        <br>
        <button onclick="compressPDF()">कंप्रेस और डाउनलोड करें</button>
    </div>

    <script>
        async function compressPDF() {
            const fileInput = document.getElementById('upload');
            if (fileInput.files.length === 0) {
                alert("कृपया एक PDF फाइल चुनें!");
                return;
            }

            const file = fileInput.files[0];
            const arrayBuffer = await file.arrayBuffer();

            // PDF लोड करें
            const pdfDoc = await PDFLib.PDFDocument.load(arrayBuffer);
            
            // कंप्रेस करने के लिए फाइल को फिर से सेव करें (Optimized)
            const pdfBytes = await pdfDoc.save({ useObjectStreams: true });

            // डाउनलोड लिंक बनाएँ
            const blob = new Blob([pdfBytes], { type: "application/pdf" });
            const link = document.createElement('a');
            link.href = URL.createObjectURL(blob);
            link.download = "compressed_file.pdf";
            link.click();
        }
    </script>

</body>
</html>
