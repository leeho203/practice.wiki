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

### 2. 이벤트 연결 제거

- `off()` 메서드는 다음 형태로 사용합니다
    - `$(selector).off();` : 모든 이벤트 제거
    - `$(selector).off(eventName);` : 특정 이벤트와 관련된 모든 이벤트 제거
    - `$(selector).off(eventName, function(){ });` : 특정 이벤트 리스너 제거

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
        $('h1').click(function(){
            $(this).html('CLICK');
            $(this).off();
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

### 3. 매개변수 context
- `$(selector, context)` : context 매개변수는 selector가 적용하는 범위를 한정
- `$(selector).find(selector)` 형태로도 쓸 수 있음

```javascript
<html>
<head>
<style>
    * {margin:0px; padding:0px;}
    div{
        margin:5px; padding:3px;
        border:3px solid black;
        border-radius:10px;
    }
</style>
<script src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
<script>
    $(document).ready(function(){
        $('div').click(function(){
            var header = $('h1', this).text();
            var paragraph = $('p', this).text();
            alert(header + ' : ' + paragraph + '\n');
        });
    });
</script>
</head>
<body>
    <div>
        <h1>Header 1</h1>
        <p>Paragraph 1</p>
    </div>
    <div>
        <h1>Header 2</h1>
        <p>Paragraph 2</p>
    </div>
    <div>
        <h1>Header 3</h1>
        <p>Paragraph 3</p>
    </div>
</body>
</html>
```

### 4. 이벤트 객체
- 자바스크립트 이벤트 객체 != jQuery 이벤트 객체
- jQuery의 이벤트 객체는 자바스크립트 이벤트 객체와는 다르게 모든 브라우저가 같은 방법으로 사용할 수 있는 방법을 제공

| 이벤트 객체 속성/메서드 | 설명 |
| --- | --- |
| event.pageX | 브라우저 화면을 기준으로 한 마우스의 X좌표 위치 |
| event.pageY | 브라우저 화면을 기준으로 한 마우스의 Y좌표 위치 |
| event.preventDefault() | 기본 이벤트 제거 |
| event.stopPropagation() | 이벤트 버블링 제거 |

- `event.preventDefault()`는 a태그의 기본 이벤트를 제거할 때 주로 사용
- `event.stopPropagation()`는 상위 태그로 이벤트가 전달되는 이벤트 버블링을 막을 때 사용
- jQuery에서 `return false;`는 `event.preventDefault()`와 `event.stopPropagation()`를 한번에 적용하는 방법으로 쓸 수 있음
- javascript에서 `return false;`는 `event.preventDefault()`만을 의미

### 5. 이벤트 강제 발생
- `trigger()` 메서드는 이벤트를 강제로 발생시킵니다
    - `$(selector).trigger(eventName)`
    - `$(selector).trigger(eventName, data)` : data는 일반적으로 배열을 집어넣음

```javascript
<html>
<head>
<style>
</style>
<script src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
<script>
    $(document).ready(function(){
        $('h1').click(function(){
            $(this).html(function(index, html){
                return html + '*'; 
            });
        });
        
        setInterval(function(){
            $('h1').last().trigger('click');
        }, 1000);
    });
</script>
</head>
<body>
    <h1>Start : </h1>
    <h1>Start : </h1>
</body>
</html>
```

```javascript
<html>
<head>
<style>
</style>
<script src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
<script>
    $(document).ready(function(){
        $('h1').click(function(event, data1, data2){
            alert(data1 + ' : ' + data2);
        });
        
        $('h1:eq(1)').trigger('click', [273, 52]);
        $('h1').eq(1).trigger('click', [273, 52]);
        $('h1').filter(':eq(1)').trigger('click', [273, 52]);
        
    });
</script>
</head>
<body>
    <h1>Start : </h1>
    <h1>Start : </h1>
</body>
</html>
```

