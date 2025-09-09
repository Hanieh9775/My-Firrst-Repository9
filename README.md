from flask import Flask, request, render_template_string, send_file
import qrcode
import io

app = Flask(__name__)

HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>QR Code Generator</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        input { width: 80%; padding: 10px; margin-bottom: 10px; }
        button { padding: 10px; }
        img { margin-top: 20px; max-width: 200px; }
    </style>
</head>
<body>
    <h1>QR Code Generator</h1>
    <form method="post">
        <input type="text" name="data" placeholder="Enter text or URL" required>
        <br>
        <button type="submit">Generate QR Code</button>
    </form>
    {% if qr_code %}
        <h2>Your QR Code:</h2>
        <img src="/qr_code.png" alt="QR Code">
        <br>
        <a href="/download" download="qrcode.png">Download QR Code</a>
    {% endif %}
</body>
</html>
"""

qr_image = None

@app.route("/", methods=["GET", "POST"])
def home():
    global qr_image
    qr_code = False
    if request.method == "POST":
        data = request.form.get("data")
        qr = qrcode.QRCode(version=1, box_size=10, border=4)
        qr.add_data(data)
        qr.make(fit=True)
        img = qr.make_image(fill_color="black", back_color="white")
        qr_image = io.BytesIO()
        img.save(qr_image, format="PNG")
        qr_image.seek(0)
        qr_code = True
    return render_template_string(HTML_TEMPLATE, qr_code=qr_code)

@app.route("/qr_code.png")
def qr_code_image():
    global qr_image
    if qr_image:
        return send_file(qr_image, mimetype="image/png")
    return "No QR code generated yet."

@app.route("/download")
def download_qr():
    global qr_image
    if qr_image:
        return send_file(qr_image, mimetype="image/png", as_attachment=True, download_name="qrcode.png")
    return "No QR code to download."

if __name__ == "__main__":
    app.run(debug=True)
