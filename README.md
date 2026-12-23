<a href="https://yongjin-gil.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/banner-night.jpg">
    <img src="images/banner-day.jpg" width="100%" alt="Yongjin Gil · Bioinformatics & AI — 연구실 둘러보기">
  </picture>
</a>

### 궁금한 것은 깊이 파고들고, 아이디어는 직접 구현합니다.

안녕하세요, 길용진입니다. 심리학을 공부하다 뇌가 어떻게 발달하는지 궁금해 생화학을 복수전공했습니다. 석사 과정에서는 유전자 발현 데이터로 마우스의 내이와 대뇌피질이 발달하는 과정을 연구했습니다.

지금은 SSAFY에서 소프트웨어와 AI를 배우고 있습니다. 연구실에서 제가 분석한 그림은 게임 속 신입 연구원의 첫 과제가 됐습니다.

**[연구실 둘러보기 ↗](https://yongjin-gil.github.io/)** · [논문 분석 코드](https://github.com/Yongjin-Gil/Cochlear_Duct) · [AI LP 듣기](https://yongjin-gil.github.io/ai-lp/)

📫 gilyongjin98@gmail.com

## 탐구한 것

### 달팽이관의 두 영역에서는 어떤 유전자가 함께 발현될까?

두 공개 데이터셋을 통합해 품질 기준을 통과한 마우스 내이 세포 **81,102개**를 분석했습니다. 달팽이관 상피세포에서 공발현 유전자를 **10개 모듈**로 나누고, *Foxg1*과 *Gata3*에 연관된 발현 양상을 비교했습니다. 각 모듈에 ClinGen의 난청 관련 유전자가 얼마나 포함되는지도 살펴봤습니다.

<a href="https://doi.org/10.3390/ijms252312700"><img src="images/cochlea.png" width="100%" alt="달팽이관 상피세포의 모듈별 중심 유전자 네트워크와 여섯 유전자의 모듈 연관성"></a>

**[IJMS · 2024 · 공동 제1저자](https://doi.org/10.3390/ijms252312700)** · [분석 코드 보기](https://github.com/Yongjin-Gil/Cochlear_Duct)  
<sub>데이터 통합 · 공발현 분석 · 해석과 시각화　|　R · Seurat · Harmony · hdWGCNA</sub>

### LHX2의 기능을 억제하면 어떤 유전자의 발현이 달라질까?

마우스 대뇌피질의 RNA-seq 원자료를 처리하고 대조군과 비교해 발현이 유의하게 달라진 **유전자 250개**를 찾았습니다. 발현이 감소한 유전자 중에는 축삭이 자라는 방향을 조절하는 유전자들이 있었습니다.

**[BBRC · 2024 · 공동 제1저자](https://doi.org/10.1016/j.bbrc.2024.150780)**  
<sub>원자료 처리 · 발현량 비교 · 기능 해석　|　FastQC · STAR · featureCounts · DESeq2</sub>

<details>
<summary><b>이어서 살펴본 질문 · 뇌 발달 시기에 따라 유전자 발현은 어떻게 조절될까?</b></summary>

후보 인핸서와 상위 전사인자, 하위 표적 유전자를 탐색하기 위해 네 가지 관점에서 자료를 비교했습니다.

- **세포 유형** — 단일세포 전사체에서 두 유전자의 발현 분포가 겹치는 세포 집단을 살펴봤습니다.
- **뇌 영역** — 성인 뇌 8개 영역에서 염색질 접근성의 차이를 비교했습니다.
- **발달 시기** — 마우스·마카크·사람의 뇌 전사체에서 유전자 간 발현 상관을 비교했습니다.
- **조절 서열** — 세 종의 인핸서에서 전사인자 결합 모티프가 얼마나 보존되는지 확인했습니다.

이 비교만으로 직접적인 조절 관계를 확정할 수는 없습니다. 앞으로는 AlphaGenome으로 조절 영역 변이의 영향을 예측하고 공개 뇌 조직 데이터와 대조해 볼 계획입니다.

</details>

## 구현한 것

### 첫 출근 연구소

**직무 체험 게임 · 2인 팀 · 개발 중**

제가 참여한 논문의 달팽이관 그림을 게임 속 과제로 옮겼습니다. 신입 연구원이 두 영역을 비교하고 퇴근 전에 동료에게 결과를 전달하는 게임입니다.

단면 사진만 받은 동료는 다음 날 같은 위치를 어떻게 찾을까요? 사진과 함께 **촬영한 두 지점을 단면도에 표시해 넘기는 화면**을 설계했습니다. 저는 공간과 동선, 업무 화면과 장면 연출을 맡았고 팀원은 게임 구현과 운영을 맡았습니다.

### 답의 근거를 확인하고, 모델의 예측을 비교했습니다

- **영화 검색과 질의응답** · 영화 964편 중 한 편을 골라 질문하면 답변과 함께 근거가 된 문단을 보여 줍니다. <sub>LangChain · LangGraph · ChromaDB</sub>
- **재활용 이미지 질의응답** · 같은 사진도 입력 크기에 따라 답이 달라져 세 가지 설정의 예측을 합쳤습니다. 검증 문항 508개 중 489개를 맞혔습니다. <sub>PyTorch · QLoRA</sub>

## 좋아서 만든 것

<table>
<tr>
<td width="50%" valign="top">
<a href="https://yongjin-gil.github.io/ai-lp/"><img src="images/ai-lp.gif" width="100%" alt="AI LP 감상 사이트와 앨범 제작 화면"></a>
<h3>AI LP</h3>
<p>이야기 한 문단이 앨범이 되는 과정을 설계했습니다. AI의 도움을 받아 프로그램을 만들고, 108개 버전을 직접 들으며 앨범 6장에 담을 34곡을 골랐습니다.</p>
<p><a href="https://yongjin-gil.github.io/ai-lp/"><b>음악 듣기 ↗</b></a> · <a href="https://github.com/Yongjin-Gil/ai-lp-studio">제작 도구</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/leetin234/seven-days-away-showcase"><img src="images/breakfast-room.jpg" width="100%" alt="호텔 조식당의 동선과 가구 배치를 검토한 개인 시안"></a>
<h3>Seven Days Away</h3>
<p>뉴욕을 여행하며 영어로 대화하는 3인 팀 게임에서 그래픽과 UI를 맡았습니다. 위 그림은 입구에서 직원과 뷔페로 가는 길이 한눈에 보이도록 제가 따로 만든 조식당 시안입니다.</p>
<p><a href="https://github.com/leetin234/seven-days-away-showcase"><b>팀 시연 보기 ↗</b></a></p>
</td>
</tr>
</table>

[연구실 책상](https://yongjin-gil.github.io/) 위에는 논문과 게임을, 창가에는 낮잠 자는 고양이를 두었습니다. 제가 좋아하는 음식 사진도 찾아보세요.

## 걸어온 길

<details>
<summary><b>학력 · 연구과제 · 자격증 펼치기</b></summary>

<br>

**학력과 교육**
- 2026.07 – 현재 &nbsp; 삼성청년SW·AI아카데미(SSAFY) 16기
- 2023.09 – 2025.08 &nbsp; 충북대학교 대학원 생명시스템학과 이학석사 · 뇌신경유전학연구실
- 2017.03 – 2023.08 &nbsp; 충북대학교 심리학 학사 · 생화학 복수전공

**참여한 연구과제**
- 유전자 발현 조절을 연구하기 위한 인간화 동물모델 개발 · 한국생명공학연구원
- 신경세포와 교세포의 상호작용이 아밀로이드베타 응집체 제거에 미치는 영향 · 한국연구재단, 교육부
- 뇌신경 발달 과정에서 세포사멸을 조절하는 원리 규명 · 충북대학교

**자격증**
- 빅데이터분석기사 · SQLD · ADsP · DAsP

</details>

<br>

<sub>유전자 네트워크 그림: Gil et al., 2024, Fig. 3의 B와 C를 잘라 다시 배치 · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></sub>
