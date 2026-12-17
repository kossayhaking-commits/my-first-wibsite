<footer>
  DIAMOND FF © 2026
  <br>
  جميع الحقوق محفوظة
</footer>

<script>
const packages = document.querySelectorAll(".package");
const selected = document.getElementById("selected");

packages.forEach(item => {
  item.addEventListener("click", () => {
    packages.forEach(p => p.classList.remove("selected"));
    item.classList.add("selected");
    selected.value = item.dataset.package;
  });
});

document.getElementById("order").addEventListener("submit", e => {
  e.preventDefault();

  if (!selected.value) {
    alert("يرجى اختيار باقة الجواهر أولاً");
    return;
  }

  alert("تم تجهيز طلبك بنجاح. سيتم تفعيل إرسال الطلبات بعد ربط قاعدة البيانات.");
});
</script>

</body>
</html>
