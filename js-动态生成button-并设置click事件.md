```js
<div id="MyDiv"></div>
<script>
function AddButton() {
     var MyDiv =document.getElementById("MyDiv");
     var bt =document.createElement("button");           //createElement生成button对象
     bt.innerHTML = '删除'; 
     bt.onclick = function () {                          //绑定点击事件
         delete(this.parentNode.parentNode.id);
     };
     pictureDiv.appendChild(bt);                         //添加到页面
}
</script>
```