# [Dreamhack] xss-2
 
| 항목 | 내용 |
|---|---|
| 플랫폼 | Dreamhack Wargame |
| 카테고리 | Web / XSS(DOM-based, 쿠키 탈취) |
| 난이도 | Bronze 1 |
 
## 문제 분석
<!-- 문제가 뭘 요구하는지 + 주어진 소스의 핵심 쿼리 -->
```python
@app.route("/vuln")
def vuln():
    return render_template("vuln.html")
```
일단 이 문제는 xss-1과 달리 /vuln에서 주소 입력값이 그대로 노출되지는 않는다.
render_template()을 통해 vuln.html 페이지로 이동한다.

vuln.html을 확인해보자.
```javascript
<div id='vuln'></div>
    <script>var x=new URLSearchParams(location.search); document.getElementById('vuln').innerHTML = x.get('param');</script>
```
xss-1에서는 서버에서 param를 보냈지만 여기서는 클라이언트의 브라우저에 있는 스크립트로 param을 꺼내서 페이지에 넣는다.

## 취약점
<!-- 어디가 왜 취약한지 한 줄 -->
사용자 입력(param)을 검증 없이 innerHTML로 페이지에 삽입한다. 브라우저의 자바스크립트에서 일어나는 DOM-based XSS이다.
## 풀이 과정
<!-- 실제로 시도한 것 — 삽질 포함! (예: '로 안 돼서 "로 바꿈) -->
처음엔 xss-1처럼 <script>를 넣어봤지만 실행되지 않았다. innerHTML로 삽입된 <script>는 브라우저가 실행하지 않기 때문이다.그래서 이벤트 핸들러를 쓰는 <img onerror> 로 바꿔서, 이미지 로딩 실패를 이용해 JS를 실행하였다.
## 페이로드
```javascript
<img src="XSS-2" onerror="location.href='/memo?memo='+document.cookie">
```
 
## 원리
<!-- 왜 이게 통했는지, 본인 말로 -->
1. DOM-based XSS: 서버가 아니라 클라이언트 JS가 입력을 innerHTML로 삽입 -> HTML로 해석됨.
2. <script> 우회: innerHTML 로 넣은 <script>는 실행 안 되는 브라우저 규칙 때문에, <img src=x onerror=... >로 에러를 일부러 내서 onerror 이벤트로 JS를 실행시켰다.
## 대응 방안
<!-- 어떻게 막나 (예: Prepared Statement / 파라미터 바인딩) -->
innerHTML 대신 textContent 사용한다.
## 배운 점
<!-- 이 문제에서 얻은 것 -->
- innerHTML 에 넣은 <script> 는 실행 안 된다. -> 이벤트 핸들러로 우회
- DOM-based XSS 개념 (삽입이 클라이언트 JS에서 일어남)
- 같은 목표(쿠키 탈취)라도 삽입 방식에 따라 페이로드가 달라진다.