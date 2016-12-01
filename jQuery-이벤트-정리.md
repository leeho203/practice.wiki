### 1. 이벤트 연결 기본
- `on()` 메서드는 다음 두가지 형태로 사용할 수 있습니다
    - `$(selector).on(eventName, function(event){ });`
    - `$(selector).on(object)`

```javascript
<html>
<head>
<style>
    .reverse{
        background:black;
        color:white;
    }
</style>
<script src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
<script>
    $(document).ready(function(){
        $('h1').on('click', function(){ 
            $(this).html(function(index, html){
               return html + '+';
            });
        });
        
        $('h1').on({
            mouseenter:function(){
                $(this).addClass('reverse');
            },
            mouseleave:function(){
                $(this).removeClass('reverse');
            }
        });
    });
</script>
</head>
<body>
    <h1>Header-0</h1>
    <h1>Header-1</h1>
    <h1>Header-2</h1>
</body>
</html>
```

- 간단한 방식으로 이벤트를 연결할 때는 다음과 같이 사용할 수 있습니다
    - $(selector).method(function(event){ });
    - 여기서 method는 `blur`, `focus`, `load`, `click`, `dblclick`, `mousedown`, `mouseup`, `keydown`, `keyup`, `ready` 등

```javascript
<html>
<head>
<style>
    .reverse{
        background:black;
        color:white;
    }
</style>
<script src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
<script>
    $(document).ready(function(){
        $('h1').hover(function(){
            $(this).addClass('reverse');
        }, function(){
            $(this).removeClass('reverse');
        });
    });
</script>
</head>
<body>
    <h1>Header-0</h1>
    <h1>Header-1</h1>
    <h1>Header-2</h1>
</body>
</html>
```