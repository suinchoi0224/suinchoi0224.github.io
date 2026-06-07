# suinchoi0224.github.io
<button onclick="changeOrder()">다음 반</button>

<script>
let classes = ["1반", "2반", "3반"];
let index = 0;

function changeOrder(){
  index++;
  document.getElementById("order").innerText = "현재: " + classes[index];
}
</script>
