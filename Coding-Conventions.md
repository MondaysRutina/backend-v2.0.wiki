## Coding Conventions Info Docs

### 👩‍🌾 Branch Convention
| git-flow 브렌치 종류 | 내용 |
|----------------------|------|
| main | 제품으로 출시될 수 있는 브랜치 |
| dev | 다음 출시 버전을 개발하는 브랜치 |
| feat | 기능을 개발하는 브랜치 |
| rel | 이번 출시 버전을 준비하는 브랜치 |
| hotf | 출시 버전에서 발생한 버그를 수정하는 브랜치 |

- 예시 : `feat/기능-이슈번호` => `feat/login-1` 

</br>
</br>

### 📟 Commit Convention
| 커밋 종류 | 내용 |
|----------|------|
| feat | 새로운 기능을 추가 |
| fix | 버그 수정 |
| design | 버그 수정 |
| !hotfix | 급하게 치명적인 버그를 고쳐야 하는 경우 |
| style | 코드 포맷 변경, 세미콜론 누락, 코드 수정이 없는 경우 |
| refactor | 프로덕션 코드(실제로 사용하는 코드) 리팩토링 | 
| comment |  필요한 주석 추가 및 변경 |
| docs | 문서 수정 |
| test | 테스트 코드, 리펙토링 테스트 코드 추가. 프로덕션 코드 변경 없음 |
| chore | 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트. 프로덕션 코드 변경 없음 |

</br>
</br>

### 🐱‍💻 Issue Convention
* issue 템플릿 사용
```
---
- name : 개발자 이름
- about : 이슈에 대한 목적 작성
- label : 라벨명 작성

---

## Description
<!-- 이슈 내용 상세 -- >

## Todo
<!-- 
- [ ] Todo 항목 
- [x] 완료한 항목
-->
