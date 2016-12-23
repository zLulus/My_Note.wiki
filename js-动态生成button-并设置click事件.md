```js
<div id="MyDiv"></div>
<script>
function AddButton() {
     var MyDiv =document.getElementById("MyDiv");
     var bt =document.createElement("button");
     bt.innerHTML = '删除';
     bt.onclick = function () {
         delete(this.parentNode.parentNode.id);
     };
     pictureDiv.appendChild(bt);
}
</script>
```