### 1. branch 규칙
* 브랜치명은 이슈 label과 번호를 따라간다    
   `feature/#42`, `bug/#5` 
* 같은 브랜치명으로 작업할시에는 브랜치 뒤에 자신의 이니셜을 붙인다  
   `setting` (x)  
   `setting-j`, `setting-h`( o)  


### 2. 커밋 규칙
* 원자단위로 커밋한다
* 앞에 prefix 붙이지 않는다

### 3. PR 규칙
* pr 요청은 아래 형태를 지킨다
```
  // title
  [prefix] 제목
  
  //content
  ## 타이틀과 동일
  내용 1줄 이상
```
* prefix는 이슈 label을 따라간다
* squash and merge를 사용한다
* pr후 dev브런치와 작업중이던 브런치 동기화 과정 필요하다