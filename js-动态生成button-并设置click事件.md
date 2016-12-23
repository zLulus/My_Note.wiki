```js
var count = 0;
    function Upload() {
        var pictureDiv =document.getElementById("pictureDiv");
        var ul =document.createElement("ul");
        count++;
 
        var li1 =document.createElement("li");
        var a =document.createElement("a");
        a.target = "_blank";
        a.href = "http://tse1.mm.bing.net/th?id=OIP.M6f894edd94c511f8fef8d44cc78aa2e4o0&pid=15.1";
        var img =document.createElement("img");
        img.src = "http://tse1.mm.bing.net/th?id=OIP.M6f894edd94c511f8fef8d44cc78aa2e4o0&pid=15.1";
        a.appendChild(img);
        li1.appendChild(a);
 
        var li2 =document.createElement("li");
        var bt =document.createElement("button");
        bt.innerHTML = '删除';
        bt.onclick = function () {
            deleteImg(this.parentNode.parentNode.id);
        };
        li2.appendChild(bt);
 
        ul.appendChild(li1);
        ul.appendChild(li2);
        ul.id = "pictureUl" + count;
 
        pictureDiv.appendChild(ul);
    }
    function deleteImg(id) {
        var pictureDiv =document.getElementById("pictureDiv");
        var target =document.getElementById(id);
        pictureDiv.removeChild(target);
}
```