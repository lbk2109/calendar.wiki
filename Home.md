# 학습 목표
* 칼렌더를 통하여 학습한 전체 프로그램의 완성

## 전체기능
* 아래 메뉴UI 구현

```
+----------------------+
| 1. 일정 등록                
| 2. 일정 검색                
| 3. 달력 보기                
| h. 도움말 q. 종료          
+----------------------+
```
## 필요기능
* HashMap
* File/FileWriter/Scanner
* SimpleDateFormat
```
date->String
   Date planDate; --input
   SimpleDateFormat formatter = new SimpleDateFormat("yyyy-MM-dd");
   String sdate = formatter.format(planDate);
String->date
   String Strdate --input
   Date date = new SimpleDateFormat("yyyy-MM-dd").parse(strDate);
```
* 윤년체크
```
public boolean isLeapYear(int year) {
	if (year % 4 == 0 && (year % 100 != 0 || year % 400 == 0))
		return true;
	return false;
}
```
### ISSUE
* 저장된 파일을 로딩후 추가 입력시 키중복 체크하는 로직이 필요함.
```
+----------------------+
| 1. 일정 등록                
| 2. 일정 검색                
| 3. 달력 보기                
| h. 도움말 q. 종료          
+----------------------+
2017-01-01:아침!  --중복
2017-01-02:점심!
2017-01-03:저녁을 먹자!!
2017-01-01:good morning dup!! --중복
명렬:(1,2,3,h,q)
```
