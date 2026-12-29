# 김범석 · AI Product Engineer

현장의 요구를 AI 에이전트와 웹 서비스로 만들고, 배포한 뒤 실제로 돌아가는지까지 확인합니다.

**[포트폴리오](https://beomseok-portfolio.vercel.app)** · [이메일](mailto:yongt102028@gmail.com)

## 대표 프로젝트

<a href="https://beomseok-portfolio.vercel.app/projects/korail"><img src="https://beomseok-portfolio.vercel.app/images/korail/pantograph-66s.jpg" width="190" align="right" alt="에이전트가 완성한 안전교육 영상의 한 장면"></a>

### [무사고잉 · 사고보고서로 안전교육 영상을 만드는 에이전트](https://beomseok-portfolio.vercel.app/projects/korail)

**코레일 「청년과 철도를 잇다」 최우수상** · 4인 팀 팀장 · 2026.10–12

사고보고서 한 쪽을 넣으면 대본, 그림, 음성, 촬영, 검사, 합성을 거쳐 1분 안팎의 영상이 나옵니다. 저는 에이전트 전체와 서버 배포를 맡았습니다.

- 배포한 서버에서 보고서 4종으로 **영상 6편을 사람 손 없이 완성** (유료 실행 9번 중 6번)
- 편당 평균 **3.77달러, 39.7분**
- 검사에서 떨어진 컷은 같은 지시를 반복하지 않고 지시문, 끝 장면, 구도 중 하나를 바꿔 다시 촬영
- 한계: 보고서 한 쪽, 사고 한 건만 읽습니다. 최종 발표에서 시연했고 현장에 도입된 단계는 아닙니다.

`Python` `LangGraph` `Spring Boot` `React` `Docker Compose` `AWS Lightsail` `GitHub Actions`

**[66초 결과 영상 보기](https://beomseok-portfolio.vercel.app/projects/korail)**

<br clear="right">

### [Digital Docent · 포트폴리오를 설명하는 AI 도슨트](https://beomseok-portfolio.vercel.app/projects/ai-docent)

개인 · 2026.10–운영 중 · [코드](https://github.com/beomseok-kim0210/digital-docent)

방문자의 질문에 근거 문서를 찾아 3D 캐릭터가 말로 답합니다. 같은 질문 102개로 비교해, 정답 문서가 상위 3개 안에 든 비율이 키워드 검색 77.5%에서 임베딩을 더한 검색 90.2%로 오른 것을 확인했습니다.

`Next.js` `TypeScript` `RAG` `Three.js`

### [크라임씬 · AI 용의자를 심문하는 추리 게임](https://beomseok-portfolio.vercel.app/projects/crime-scene)

개인 · 2026.07–개발 중

사건의 진실은 서버에 고정하고, 모델에는 비밀을 넘기지 않아 우회 질문에도 정답이 새지 않게 했습니다.

`Next.js` `TypeScript` `Three.js` `Supabase` `OpenAI API`

### [BCOS · AI 코딩 에이전트의 작업 규약](https://github.com/beomseok-kim0210/bcos)

개인 · 2026.08–09 · 실험 단계

구현하는 AI와 리뷰하는 AI를 나누고, 사람이 마지막에 승인합니다. 테스트 234개를 모두 통과한 작업도 실제 문서를 읽지 못해 리뷰에서 반려했고, 이후 실제 문서 재현을 완료 기준에 넣었습니다.

`TypeScript` `Codex` `Claude Code`

## 팀 프로젝트

| 프로젝트 | 맡은 일 |
| --- | --- |
| [행가래](https://beomseok-portfolio.vercel.app/projects/hangarae) · 재활 자세 추적<br>SSAFY 공통 프로젝트 1위 · 6인 | 관절 21개의 3D 좌표를 게임 판정, 실시간 피드백, 3D 재생 화면으로 구현 |
| [ARMI](https://beomseok-portfolio.vercel.app/projects/armi) · 음성 돌봄 AI<br>SSAFY 자율 프로젝트 · 6인 | 환자의 말을 5개 처리 경로로 나누는 LangGraph 분기, 환자·의료진 화면 |
| [Wedding Dress AI](https://beomseok-portfolio.vercel.app/projects/wedding) · 드레스 착용 비교<br>생성형 AI 활용 산업 융합 최우수상 · 5인 | 3D 복원 모델 검증, 역할별 프롬프트 구조 설계 |

## 기술

- **AI** Python · LangGraph · RAG(BM25 + 임베딩) · LLM·이미지·영상 생성 API · PyTorch
- **웹** TypeScript · Next.js · React · Vue · Three.js
- **백엔드·배포** Spring Boot · Django · PostgreSQL · Docker Compose · AWS Lightsail · GitHub Actions
