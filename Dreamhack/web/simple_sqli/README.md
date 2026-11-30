# [Dreamhack] simple_sqli
 
| 항목 | 내용 |
|---|---|
| 플랫폼 | Dreamhack Wargame |
| 카테고리 | Web / SQL Injection |
| 난이도 | Bronze2 |
 
## 문제 분석
주어진 app.py파일 코드를 살펴보고 취약점을 찾아 그 취약점을 이용해 sql injection을 통해 플래그를 얻어내는 문제
```python
userid = request.form.get('userid')
        userpassword = request.form.get('userpassword')
        res = query_db(f'select * from users where userid="{userid}" and userpassword="{userpassword}"')
```
 
## 취약점
입력받은 userid와 userpassword를 그대로 사용해서 로그인을 진행하였기 때문에, 입력값에 sql 쿼리문을 작성한다면 sqli를 통한 공격이 가능해져 버린다.
 
## 풀이 과정
처음 시도할 시 sqli를 배우고 실습할 때 보통 admin'을 사용했던 습관 때문에 계속 이렇게 시도했지만 될리가 없다. 오래 못찾지는 않았지만 이런거 하나하나 면밀하게 파악해야 한다는 것을 깨달았다.
 
## 페이로드
```
admin" --
```
 
## 원리
sqli의 원리이다. 입력한 id는 쌍따옴표""안에서 처리 되는데 admin"으로 강제로 닫아버리고 그 뒤의 입력값은 --으로 주석처리해버리면 
```sql
select * from users where userid="admin" --" and userpassword="..."
```
--뒤로는 비밀번호 검사가 사라져서 로그인이 가능하게 되어버린다. 즉, 비밀번호 검사를 무효화 시켜버린 것이다.
 
## 대응 방안
Prepared Statement을 사용하여 입력값을 쿼리 문법이 아니라 그저 데이터로만 취급하게 한다.
```python
#예 
query_db('select * from users where userid=? and userpassword=?', (userid, userpassword))
```
 
## 배운 점
-따옴표 종류(' vs ")를 서버 쿼리에 맞춰야 한다. 습관대로 '만 쓰면 안 되고, 반드시 소스 코드를 보고 맞춰야 한다. 

<img width="932" height="80" alt="image" src="https://github.com/user-attachments/assets/5c2fa3d5-8bc0-47d1-8e91-71e1d18d65bf" />
