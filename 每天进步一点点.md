Welcome to the js wiki!
1、js三种引入方式--行内式、外链式、内嵌式。扩展--伪协议
2、js的简单使用：
<script>
        
        // get:获取（拿到这个元素）
        // set:设置（改变这个值）
        // Element：元素（Elements）
        // By：通过
        // ID:id名字
       //谁发生事件
      //获取元素
    //    alert(document.getElementById('box'));
    //    alert(document.body); // 只有body可以这么获取

    // 获取元素
    document.getElementById('box');
    // 添加事件  .:的
    document.getElementById('box').onclick = function(){
        // 发生事件之后产生的效果
        alert('单击事件');
    }
    </script>
3、事件的种类：
        onclick：单击事件
        ondblclick:双击事件

        onmouseover:鼠标经过事件
        onmouseout:鼠标离开事件

        onmouseleave:鼠标离开事件
        onmouseenter:鼠标经过事件

        onmousedown:鼠标按下事件
        onmouseup:鼠标的抬起事件

        oncontextmenu:右键事件