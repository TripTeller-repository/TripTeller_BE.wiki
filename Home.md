<div align="left">
  <img src="https://github.com/TripTeller-repository/TripTeller_BE/assets/127278410/dca64f77-2b4a-40f9-8ad6-f30ac718667d" alt="마스터머지">
</div>

### 1. 기능별 브랜치 생성:

* 각 개발자는 작업 중인 기능별로 명확한 이름으로 브랜치 생성<br />
(예: dev#1-기능명, dev#2-버그수정)<br />
* commit 메시지 템플릿으로 컨벤션 통일<br /><br />

### 2. 개별 개발 및 병합:
* 각 개발자는 할당된 기능을 브랜치에서 독립적으로 개발<br />
* 완료된 기능은 dev 브랜치에 차례대로 병합<br />
* 최신 버전만 유지하며, 병합 후 가장 최신 버전을 제외한 이전 브랜치는 삭제<br /><br />

### 3. 마스터 브랜치 병합:
* dev 브랜치가 완료되면 코드 리뷰를 위한 Pull Request 생성<br />
* 리뷰 후 문제 없으면 master 브랜치에 병합<br />

