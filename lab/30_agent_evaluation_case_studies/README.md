# AI 에이전트 출시 전 평가: 공개 사례 11편과 시사점

기준일 2026-11-27 · 비즈니스·기획 담당자용 요약

> 개인 학습용 정리이며 AWS의 공식 견해가 아닙니다. 그림과 수치의 권리는 각 원 게시자에게 있으며, 그림은 이 저장소 라이선스(MIT)의 대상이 아닙니다.

**한 줄 결론**: 공개 사례에서 AI·에이전트는 시험, 증거 수집, 채점을 맡고, AI 채점 점수는 기준에 못 미친 버전의 출시를 멈추는 조건으로 쓰입니다. 출시 승인은 사람이 하며, 승인을 AI에게만 맡긴 사례는 이번 조사에서 찾지 못했습니다.

## 배경

**AI 에이전트가 시범 적용(PoC)을 넘어 확산되는 단계**

- 많은 기업이 AI 에이전트 시범 적용을 마치고 여러 부서로 확산을 준비하고 있습니다.
- 이 단계에서 공통으로 부딪히는 상황은 다음과 같습니다.
  - 에이전트가 부서마다 다른 클라우드, 개발 도구, 외부 제품으로 만들어집니다.
  - 에이전트 수가 몇 개에서 수십 개로 빠르게 늘어납니다.
  - 출시 전에 품질과 안전을 확인할 공통 기준과 승인 절차가 아직 없습니다.
  - 사람이 하나씩 평가하기 어려워, 평가 자체를 AI·에이전트에게 맡기려 합니다 ("에이전트를 평가하는 에이전트").

**이 문서의 목적**

- 출시 전 평가 체계를 설계하기 전에 참고할 수 있도록, 비슷한 문제를 먼저 푼 회사들의 공개 사례를 정리했습니다.
- 사례는 다음 네 가지 질문을 기준으로 골랐습니다.
  1. 여러 팀이 만든 에이전트를 출시 전에 누가, 어떤 기준으로 승인하는가
  2. 만든 곳과 방식이 서로 다른 에이전트를 어떻게 같은 기준으로 평가하는가
  3. 에이전트가 수십 개로 늘면 평가를 어떻게 운영하는가
  4. 평가를 맡은 AI·에이전트의 판정을 믿을 수 있는가

**이 문서에서 쓰는 용어**

- **AI 에이전트**: 도구를 써서 조회, 작성, 발송 같은 작업을 스스로 이어서 하는 AI
- **규칙 검사**: 코드가 조건을 기계적으로 확인합니다. 같은 입력이면 결과가 늘 같습니다.
- **AI 채점**: 다른 AI가 답을 읽고 점수를 매깁니다 (LLM-as-a-judge). 같은 입력에도 점수가 조금씩 흔들릴 수 있습니다.
- **평가 에이전트**: AI 채점에 더해 시험 설계, 가상 사용자 역할, 증거 수집까지 맡는 AI
- **실행 기록(트레이스)**: 에이전트가 어떤 도구를 어떤 순서로 불렀고 무엇을 받았는지 남긴 기록

**조사 범위와 읽는 법**

- 범위: AWS Machine Learning Blog, AWS Architecture Blog, AWS 기술 블로그(Korea)의 2025~2026년 글 중 공개 사례 11편(고객 사례 9편, Amazon 내부 사례 2편)과 AWS 밖 사례 3건
- 읽는 법: 5분이면 1장을 봅니다. 비슷한 사례는 1장 목록에서 골라 2장에서 확인합니다. 직접 시작한다면 4장을 봅니다.
- 구성: 1장 요약 → 2장 사례 상세 → 3장 질문별 근거와 남은 공백 → 4장 평가 체계 설계 전에 할 일 → 5장 출처
- 표기: (회사 발표) 사례 회사가 밝힌 수치로 독립 검증 없음 · (AWS 발표) AWS·Amazon이 자기 시스템에 대해 밝힌 수치 · (해석) 이 문서의 해석
- 한계
  - AWS 블로그 위주로 골라 AWS 환경의 사례가 대부분입니다.
  - 수치는 회사 발표이며 독립적으로 검증되지 않았습니다.
  - 공개 사례는 성공 사례 위주입니다.
  - 제품의 정식 출시(GA)·미리 보기(Preview) 상태는 2026년 11월 기준이며 바뀔 수 있습니다.
- 그림: 원문 그림 6장은 출처를 밝혀 인용했습니다. 그림을 누르면 원본 크기로 볼 수 있습니다.

## 1. 요약

**네 가지 질문에 대한 답**

| 질문 | 사례가 보여 준 답 | 대표 사례 |
|---|---|---|
| 1. 누가, 어떤 기준으로 출시를 승인하는가 | 시험 문항과 기준 점수로 미달 버전의 출시를 자동으로 멈춥니다. 기준에는 규칙 검사와 AI 채점이 함께 쓰입니다. 최종 승인은 위원회나 담당자가 합니다. | Standard Bank, Motorway, AWS 영업 지원, 삼성 스마트 TV |
| 2. 만든 곳과 방식이 다른 에이전트를 같은 기준으로 평가할 수 있는가 | 개발 도구와 상관없이 쓰는 공용 평가 체계를 둡니다. 연결 방식은 접속 주소로 밖에서 시험하거나, 실행 기록을 받아 채점하는 두 가지입니다. 다른 클라우드에서 운영되는 에이전트를 평가한 사례는 이번 조사에서 찾지 못했습니다. | Amazon 내부, LinkedIn, GovTech Litmus (AWS 밖 사례) |
| 3. 수십 개로 늘면 평가를 어떻게 운영하는가 | 공용 평가 체계와 에이전트 등록부로 관리합니다. 등록부의 승인 조건에 평가 점수를 묶은 사례는 이번 조사에서 찾지 못했습니다. | Amazon 내부, 경신홀딩스 |
| 4. 평가를 맡은 AI의 판정을 믿을 수 있는가 | 승인을 AI에게만 맡기지 않습니다. 평가자를 먼저 시험하고, 평가 데이터를 점검하고, 만드는 AI와 검사하는 AI를 나눕니다. | Smarsh, IGAWorks, Property Finder, 매경AX |

**블로그 11편 한 줄 요약** (결과 수치는 회사 발표입니다. 자세한 내용은 2장에 있습니다.)

**출시 전에 승인하는 관문**

1. [Standard Bank Group](https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/) (은행): 에이전트가 증거를 모으고 AI가 채점하며, 출시 승인은 위원회가 합니다. **심사 2주 → 약 2시간**
2. [Motorway](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-a-production-blueprint-with-strands-and-agentcore/) (영국 온라인 중고차 경매): 규칙 검사와 AI 채점으로 된 3개 층의 기준 점수 중 하나라도 미달이면 배포를 막습니다. **오답 8건 중 1건 → 50건 중 1건**
3. [AWS 영업 지원 에이전트](https://aws.amazon.com/blogs/machine-learning/building-trust-in-ai-agents-a-production-ready-evaluation-framework-with-amazon-bedrock-agentcore/) (AWS 내부): 배포마다 고위험 문항을 시험하고, 이전 버전보다 나빠지면 배포를 막습니다. **통과율 93% → 96%**
4. [삼성 스마트 TV 앱 데이터 에이전트](https://aws.amazon.com/ko/blogs/tech/amazon-bedrock-agentcore-multi-datasource-nlp-agent-production/) (전자): 코드를 고칠 때마다 자동으로 평가해 답변 누락 같은 "조용한 실패"를 잡습니다. **정확도 0.75(불합격) → 0.90(합격)**

**평가를 AI·에이전트가 맡는 방식**

5. [Smarsh](https://aws.amazon.com/blogs/architecture/automating-agentic-ai-well-architected-reviews-with-the-aws-agentic-ai-lens/) (규제 산업 소프트웨어): Claude가 출시 전 검토 150개 항목을 증거와 함께 판정하고, 사람이 검증합니다. **검토 며칠 → 몇 시간**
6. [매경AX](https://aws.amazon.com/ko/blogs/tech/genai-audio-podcast-with-maekyungax/) (언론): 검사용 AI가 대본을 기사와 대조하고, 반복해서 실패하면 담당자가 검토합니다. **4주 만에 운영 시작**

**여러 에이전트를 중앙에서 관리**

7. [Amazon 내부](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-real-world-lessons-from-building-agentic-systems-at-amazon/) (전자상거래): 수천 개 사내 에이전트에 공용 평가 체계를 적용하고, 고객 서비스 에이전트는 가상 고객으로 시험합니다. **성과 수치 미공개**
8. [경신홀딩스](https://aws.amazon.com/ko/blogs/tech/ks-ax-ai-platform-with-bedrock-agentcore/) (자동차 부품 제조): 등록부에서 에이전트를 승인하고, 에이전트별로 일괄 AI 채점합니다. **성과 수치 미공개**

**마케팅 분야 사례**

9. [IGAWorks(아이지에이웍스) 클레어](https://aws.amazon.com/ko/blogs/tech/igaworks-claire-agentic-agent-with-amazon-bedrock-agentcore-part-1/) (마케팅 데이터 플랫폼): 마케터용 분석 에이전트를 평가 결과로 개선했습니다. **첫 평가 실패의 대부분이 평가 데이터 결함**
10. [Volkswagen Group](https://aws.amazon.com/blogs/machine-learning/reimagine-marketing-at-volkswagen-group-with-generative-ai/) (자동차 마케팅): 생성 이미지를 브랜드 가이드라인 기준으로 AI가 채점하고, 브랜드 전용 채점 AI를 학습시켰습니다. **정량 성과 미공개**

**평가 자체가 틀린 경우의 교훈**

11. [Property Finder](https://aws.amazon.com/blogs/machine-learning/fix-evaluation-bias-to-unlock-better-models-on-amazon-bedrock/) (부동산 플랫폼, 이미지 분류 모델): 정답 표시의 96.8%가 기존 모델의 출력이라 새 모델이 모두 나빠 보였습니다. **정답을 다시 붙인 뒤 정확도 0.55 → 0.81 (조정용 세트 기준)**

## 2. 사례 상세

각 사례의 "시사점"은 이 문서의 해석입니다.

### 2.1 출시 전에 승인하는 관문

#### Standard Bank Group · 은행 · AWS ML Blog, 2026-11-20

- **문제**: 생성형 AI 앱마다 위험 위원회의 승인이 필요했습니다. 사람이 문서를 읽고 앱을 직접 시험해야 해서, 출시 과정에서 가장 느린 단계였습니다.
- **한 일**
  - 사전 평가 에이전트가 코드와 문서에서 증거를 찾아 심사 질문 약 40개에 미리 답합니다.
  - 주제에서 벗어난 질문과 변형 질문으로 앱을 직접 시험합니다.
  - AI 채점이 은행 정책을 포함한 300개 이상 문항으로 점수를 매기고, 표준 보고서를 만듭니다.
  - 승인은 그대로 위원회가 합니다.
- **결과**: 앱 6건 기준으로 수작업 2주가 약 2시간으로 줄었습니다. 보완 후 위험 점수가 14% 개선됐습니다 (회사 발표).
- **시사점**: "에이전트가 증거를 만들고 사람이 승인하는" 출시 관문의 대표 사례입니다.

<img src="img/standard-bank__risk-assessment-architecture.png" width="560" alt="사전 평가 에이전트가 증거를 모으고 AI가 채점한 뒤 위원회가 승인하는 흐름도">

**그림 — 증거 수집에서 위원회 승인까지.** 사전 평가 에이전트가 증거를 모으고, 질문 생성 → 앱 시험 → AI 채점 → 보고서 순으로 진행됩니다. 결과는 위원회의 승인 단계와 개발팀의 보완 목록으로 전달됩니다. 출처: "How Standard Bank Group automates AI risk assessment for generative AI", AWS Machine Learning Blog, 2026-11-20, [링크](https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/)

#### Motorway · 영국 온라인 중고차 경매 · AWS ML Blog, 2026-07-23

- **문제**: 딜러 최대 8,000명이 쓰는 검색 에이전트가 그럴듯하지만 틀린 결과를 냈습니다. 오답이 8건 중 1건, 장애가 월 12건이었습니다.
- **한 일**
  - 3개 층에 기준 점수를 두고, 하나라도 미달이면 배포를 막습니다. 1층은 규칙 검사, 2·3층은 AI 채점입니다.
  - 가상 사용자와 여러 차례 대화를 주고받으며 미리 시험합니다 (사용자 시뮬레이션).
  - 출시 직전에는 실제 요청을 복사해 새 버전에 4시간 이상 돌려 봅니다. 이때 답은 사용자에게 보내지 않습니다.
  - 운영 중에는 대화의 1~5%만 골라 채점합니다.
- **결과**: 오답 8건 중 1건 → 50건 중 1건, 작업 완료율 82% → 96%, 월 장애 12건 → 2건, 문제 발견 시간 몇 시간 → 몇 분 (회사 발표).
- **시사점**: 규칙 검사와 AI 채점을 함께 쓰고 하나라도 미달이면 멈추는 방식은, 여러 팀이 함께 쓰는 출시 관문의 기본형으로 참고할 수 있습니다.

![도구 사용, 추론, 답변 품질 3개 층의 기준 점수와 자동 차단 흐름도](img/motorway__three-layer-eval-thresholds.png)

**그림 — 층별 기준 점수와 자동 차단.** 도구 사용은 규칙 검사로 95% 초과, 추론과 답변 품질은 AI 채점으로 각각 85%·90% 초과가 기준입니다. 하나라도 미달이면 차단(Block)하고, 모두 통과해야 배포(Deploy)합니다. 출처: "Evaluating AI Agents: A production blueprint with Strands and AgentCore", AWS Machine Learning Blog, 2026-07-23, [링크](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-a-production-blueprint-with-strands-and-agentcore/)

#### AWS 영업 지원 에이전트 · AWS 내부 영업 조직 · AWS ML Blog, 2026-10-16

- **문제**: 출시 전 시험에서 매출 "$410.08"을 "$410.08 Million"으로 답하는 등 유창하지만 틀린 답을 냈습니다. 데이터·도구·지시문 변경이 서로 어긋난 구간에서는 통과율이 78%에서 38%로 떨어졌습니다.
- **한 일**
  - 고위험 핵심 문항 15개를 배포할 때마다 시험하고, 품질이 떨어지거나 안전 위반이 나오면 즉시 막습니다.
  - 최종 관문 200문항에서는 직전 버전보다 나쁘거나, 운영 중인 버전을 넘지 못하거나, 기준 미달 문항이 많으면 배포가 자동으로 멈춥니다.
- **결과**: 3개월간 통과율 93% → 96%, 근거 없는 답(환각) 1만 건당 138건 → 52건 미만 (AWS 발표). 다른 고객의 데이터를 돌려주던 변경을 운영 전에 막았습니다.
- **시사점**: 평균 점수 하나가 아니라 "이전 버전 대비"와 "문항별 하한"을 함께 봐야 숨은 품질 저하를 잡을 수 있습니다.

#### 삼성 스마트 TV 앱 데이터 에이전트 · 전자 (200여 개국 TV 앱 서비스) · AWS 기술 블로그, 2026-08-31

- **문제**: 데이터 질의 에이전트를 운영에 올려야 했지만, 수동 테스트뿐이었고 품질 기준이 없었습니다.
- **한 일**
  - 코드를 고칠 때마다 평가가 자동으로 돌고, 기준에 못 미치면 배포를 막도록 연결했습니다.
  - 원문은 장기적으로 "결과가 흔들리지 않는 규칙 검사(도구 호출 순서 등)는 차단 기준으로, AI 채점 점수는 추세 관찰용으로" 쓰기를 권합니다.
- **결과**: 도구는 맞게 불렀지만 답변에 결과를 빠뜨린 "조용한 실패"를 사람 검토 없이 잡았습니다. 시연에서는 AI가 채점한 평균 정확도 0.75로 불합격했고, 지시문을 고친 뒤 0.90으로 합격했습니다 (회사 발표).
- **시사점**: AI 채점 점수로도 막을지, 규칙 검사로만 막을지는 설계 선택입니다. 3장에서 두 방식을 비교합니다.

![답변 누락으로 평균 정확도 0.75, 불합격 판정이 나온 자동 평가 결과 화면](img/samsung-tv__ci-eval-fail.png)

**그림 — 자동 평가가 "조용한 실패"를 잡은 화면.** 에이전트가 도구로 앱 23개 목록을 받고도 답변에 넣지 않아 해당 문항이 0점이 됐고, 평균 0.75로 불합격(FAIL) 판정을 받았습니다. 출처: "Amazon Bedrock AgentCore로 멀티 데이터소스 자연어 질의 에이전트를 프로덕션에 배포하기", AWS 기술 블로그 (AWS Korea Tech Blog), 2026-08-31, [링크](https://aws.amazon.com/ko/blogs/tech/amazon-bedrock-agentcore-multi-datasource-nlp-agent-production/)

### 2.2 평가를 AI·에이전트가 맡는 방식

#### Smarsh · 규제 산업 소프트웨어 · AWS Architecture Blog, 2026-10-28

- **문제**: "모든 에이전트 솔루션은 고객에게 제공하기 전에 아키텍처 검토를 통과해야 한다"는 내부 규칙이 있었습니다. 모범 사례 150개를 사람이 검토하면 며칠이 걸렸습니다.
- **한 일**
  - 검토 기준과 판정 규칙을 Claude가 반복해서 쓸 수 있는 작업 지침 묶음(skill)으로 만들었습니다.
  - Claude는 코드 저장소를 읽기만 하며, 항목마다 증거를 인용해 판정합니다. 증거가 없으면 "검토 안 함"으로 둡니다.
  - 결과는 사람이 검증할 초안입니다.
- **결과**: 150개 항목 초안을 며칠이 아닌 몇 시간 만에 만들었고, 인증 없이 외부에서 접속할 수 있는 입구 같은 고위험 공백을 찾았습니다. 쓰기 전에 가짜 저장소 2개로 평가 기능부터 시험했는데, skill을 쓰면 시험 16개를 모두 통과했고 쓰지 않으면 8개만 통과했습니다 (회사 발표).
- **시사점**: 평가 에이전트를 여러 번 쓸 수 있는 검토 기능으로 만들고, 쓰기 전에 그 기능부터 시험합니다.

![Claude skill이 코드 저장소에서 증거를 모아 판정하고 사람이 검증하는 검토 흐름도](img/smarsh__agentic-lens-review-flow.png)

**그림 — 평가 기능을 재사용 가능한 skill로 만들고 사람이 검증.** Claude skill이 저장소의 문서·인프라 코드·테스트를 읽기 전용으로 조사해 항목마다 증거를 달아 판정합니다. 초안은 아키텍트가 검증하고, 보완 목록은 출시 관문으로 넘어갑니다. 가로로 긴 그림이라 누르면 원본 크기로 볼 수 있습니다. 출처: "Automating agentic AI Well-Architected reviews with the AWS Agentic AI Lens", AWS Architecture Blog, 2026-10-28, [링크](https://aws.amazon.com/blogs/architecture/automating-agentic-ai-well-architected-reviews-with-the-aws-agentic-ai-lens/)

#### 매경AX · 언론 · AWS 기술 블로그, 2025-11-27

- **문제**: 뉴스로 팟캐스트 대본을 자동 생성할 때, 기사에 없는 내용이나 수치 왜곡(환각)이 가장 큰 위험이었습니다.
- **한 일**
  - 대본을 만드는 AI와 검사하는 AI를 나눴습니다.
  - 검사용 AI가 대본을 사실 단위로 쪼개 기사와 대조하고 "뒷받침됨 / 모순"으로 판정합니다. 예를 들어 금융 지표 "0.25%p"를 "약 0.3%p"로 바꾼 문장은 모순입니다.
  - 문제가 된 대사만 최대 2회 다시 만들고, 그래도 실패하면 자동 생성에서 빼서 담당자가 검토합니다.
- **결과**: 4주 만에 운영을 시작했고, 에피소드 1편을 약 30분에 만듭니다. 회사는 100% 자동화보다 핵심 지점에 사람이 개입하는 편이 신뢰성과 효율 모두 나았다고 밝혔습니다 (회사 발표).
- **시사점**: "만드는 AI와 검사하는 AI를 나누고, 반복 실패는 사람에게 넘기는" 방식은 생성 콘텐츠 검수에 참고할 수 있습니다.

### 2.3 여러 에이전트를 중앙에서 관리

#### Amazon 내부 · 전자상거래 · AWS ML Blog, 2026-02-18

- **문제**: 2025년 이후 조직 전반에서 에이전트가 수천 개로 늘었습니다. 최종 답만 보는 평가로는 실패 원인을 알 수 없었고, 개발 도구마다 평가 방식이 달랐습니다.
- **한 일**
  - 어떤 개발 도구로 만든 에이전트든 함께 쓰는 공용 평가 체계를 만들었습니다. 지표는 최종 답변, 구성 요소, 모델의 3개 층입니다.
  - 고객 서비스 에이전트는 익명화한 과거 문의를 바탕으로 AI가 연기하는 가상 고객이 의도 파악 능력을 시험합니다.
  - 도구 설명 형식을 조직 공통 표준으로 맞췄고, 평가 결과 일부는 사람이 정기적으로 감사합니다.
- **결과**: 성과 수치는 공개하지 않았고, "수천 개 에이전트"라는 규모만 밝혔습니다 (AWS 발표).
- **시사점**: 에이전트가 수십 개로 늘면 팀마다 평가를 따로 만들지 말고, 공용 평가 체계 위에 팀별 지표를 더합니다.

#### 경신홀딩스 · 자동차 부품 제조 · AWS 기술 블로그, 2026-10-06

- **문제**: 구성원이 직접 에이전트와 도구를 만들기 시작했습니다. 무엇이 있는지 찾고, 누가 승인해 공개할지 정할 장치가 필요했습니다.
- **한 일**
  - 에이전트·도구·스킬 등록부(레지스트리)를 만들었습니다. 상태는 초안 → 제출 → 승인·반려 → 폐기 순으로 바뀌고, 관리자만 바꿀 수 있습니다. 승인된 것만 검색에 나옵니다.
  - 관리자가 에이전트별 최근 대화를 골라 일괄로 AI 채점하고, 실패 원인 묶음과 개선 권고를 받습니다.
- **결과**: 점수를 보고 먼저 고칠 에이전트를 고릅니다. 다만 **평가 점수는 승인 조건이 아닙니다**. 채점은 비용 때문에 관리자가 실행할 때만 돌아갑니다 (회사 발표).
- **시사점**: 등록부와 평가는 함께 운영되지만 서로 연결되지는 않았습니다. "평가 통과 = 승인 조건"으로 묶는 것은 각 조직이 설계할 부분입니다.

![관리자가 에이전트 하나를 골라 대화 20개를 일괄 채점하고 항목별 점수를 보는 화면](img/kyungshin__batch-evaluation-screen.png)

**그림 — 관리자가 에이전트 하나를 골라 일괄 채점하는 화면.** 대화 20개와 평가 항목 9개를 골라 실행합니다. 화면 안내문은 AI 채점을 호출할 때마다 요금이 붙어 관리자가 실행할 때만 채점한다고 적고 있습니다. 결과는 항목별 점수 막대(간결성 45점, 도움 정도 86점, 나머지 100점)입니다. 출처: "경신홀딩스의 AX 도입을 위한 에이전트 플랫폼 구축: Amazon Bedrock AgentCore로 사내 데이터를 연결하고 에이전트를 운영하기", AWS 기술 블로그 (AWS Korea Tech Blog), 2026-10-06, [링크](https://aws.amazon.com/ko/blogs/tech/ks-ax-ai-platform-with-bedrock-agentcore/)

### 2.4 마케팅 분야 사례

#### IGAWorks(아이지에이웍스) 클레어 · 마케팅 데이터 플랫폼 · AWS 기술 블로그, 2026-10-26

- **문제**: 데이터 조회 언어(SQL)를 모르는 마케터의 질문("최근 30일 연령대별 매출")에 조회문을 만들어 답하는 분석 에이전트입니다. 고정된 흐름으로는 늘어나는 질문 유형을 감당하지 못했습니다.
- **한 일**
  - 약 1개월의 시범 적용을 "평가 결과로 개선하는" 방식으로 운영했습니다.
  - 여러 차례 주고받는 대화 시나리오와 판정 기준을 담은 시험 세트를 배포된 에이전트에 돌리고, AI가 목표 달성률·정확성·도움 정도를 채점합니다.
  - 판정 기준은 고정된 숫자가 아니라 "답의 수치가 실제 실행한 조회 결과와 일치하는가" 같은 과정 기준입니다.
- **결과**: 수동 테스트는 통과했는데 첫 목표 달성률은 절반 미만이었습니다. 원인 대부분은 평가 데이터의 결함이었습니다 (예: 시점마다 바뀌는 숫자를 정답으로 고정). 평가 데이터를 고친 뒤 단일 질문 시나리오는 모두 통과했습니다. 이후 지시문과 구조를 개선해 복합 분석 질문의 응답 시간을 프로토타입 대비 약 60% 줄였습니다 (회사 발표).
- **시사점**: 에이전트를 평가하기 전에 평가 데이터부터 검증합니다.

![한국어 판정 기준 3개를 AI가 확인한 설명이 붙은 채점 결과 화면](img/igaworks__eval-result-example.png)

**그림 — 한국어 판정 기준을 AI가 하나씩 확인한 채점 결과 예시.** 원문이 평가 결과 예시로 보여 준 화면입니다. 대화 25개, 목표 달성률 0.96이며, "'지난달'을 직전 달력월로 해석", "매출 수치가 실제 실행한 조회 결과와 일치" 등 기준 3개를 확인한 설명이 붙어 있습니다. 출처: "아이지에이웍스 클레어의 Agentic AI PoC 여정: Amazon Bedrock AgentCore로 설계하고 평가하기", AWS 기술 블로그 (AWS Korea Tech Blog), 2026-10-26, [링크](https://aws.amazon.com/ko/blogs/tech/igaworks-claire-agentic-agent-with-amazon-bedrock-agentcore-part-1/)

#### Volkswagen Group · 자동차 마케팅 (10개 브랜드) · AWS ML Blog, 2026-03-30

- **문제**: 생성한 차량 이미지 수백~수천 장이 브랜드별 가이드라인을 지키는지 사람이 다 볼 수 없었습니다. 기존 화질 지표는 틀린 부품을 잡지 못했습니다.
- **한 일**
  - 이미지를 이해하는 AI가 휠·그릴 등 부품별로 1~5점을 매기고, 브랜드 가이드라인(색, 연출, 지역 규제 등)을 지켰는지도 채점합니다.
  - 가이드라인에 맞는 예시와 어긋나는 예시를 각 1,000개 합성해, Amazon Nova Pro를 브랜드 전용 채점 AI로 추가 학습시켰습니다.
- **결과**: 정량 성과는 공개하지 않았습니다. 영국용 이미지에 들어간 독일식 번호판을 2/5점으로 잡은 예를 들었고, 10개 브랜드별 채점 AI로 넓힐 수 있다고 밝혔습니다 (회사 발표).
- **시사점**: 팀·브랜드마다 기준이 다르면 공통 채점 틀 위에 브랜드별 기준을 얹습니다.

### 2.5 평가 자체가 틀린 경우의 교훈

#### Property Finder · 부동산 플랫폼 · AWS ML Blog, 2026-10-27 · 이미지 분류 모델 (에이전트 아님)

- **문제**: 더 저렴한 모델로 바꾸려 했는데 모든 대안이 나빠 보였습니다. 정답 표시(라벨)의 96.8%가 기존 모델의 예측을 그대로 쓴 것이어서, 기존 모델을 닮을수록 점수가 높아지는 순환 평가였습니다.
- **한 일**: 전문가가 기존 모델의 출력을 보지 않고 이미지 356장에 정답을 새로 붙였습니다. 조정용 세트와 최종 비교용 세트를 나눴습니다.
- **결과**: 바꾼 모델의 정확도가 조정용 세트 기준 0.55에서 0.81로 올랐습니다. 비용은 약 86% 절감(회사 추정), 응답 지연은 40~60% 줄었습니다 (회사 발표).
- **시사점**: 각 팀이 가져온 정답 세트가 기존 시스템의 출력에서 나온 것인지 먼저 확인합니다.

### 2.6 다른 회사 사례 (AWS 밖)

- **GovTech Singapore Litmus** (싱가포르 정부 기술청)
  - 기관의 AI 앱을 접속 주소와 인증 키로 연결하면, 중앙에서 출시 전 안전성 시험(유해성·편향·허위 정보 등)을 돌려 통과/실패와 보완 조언을 줍니다.
  - 정부 기관의 약 3분의 1이 Litmus와 운영 중 감시 도구 Sentinel을 쓰고 있습니다 (GovTech 발표).
  - 앱을 어디서 어떻게 만들었든 접속 주소로 연결하므로, 제각각 만든 앱을 한 기준으로 시험하는 데 가장 가까운 운영 방식입니다 (해석). 다만 앱의 안전성 시험이며, 에이전트의 행동 평가는 아닙니다.
- **Microsoft Digital** (Microsoft 사내 IT, 2026-05-21, 회사 발표)
  - 개발 도구의 위험도에 따라 4단계로 통제하고, 사내 카탈로그에 올리기 전에 보안·개인정보·책임 있는 AI 검토를 거칩니다. 새 에이전트는 14일 안에 등록해야 합니다.
  - 출시 전 평가 요건과 성과 수치는 밝히지 않았습니다 ("아직 측정 여정 중").
- **LinkedIn** (2025-09-10, 회사 발표)
  - 에이전트 플랫폼을 사내 "통합 평가 플랫폼"과 연결하고, 실행 기록(트레이스)을 평가 데이터로 씁니다. 중앙 에이전트 등록부를 운영합니다.
  - 에이전트 수와 평가 수치는 공개하지 않았습니다.

## 3. 질문별 근거와 남은 공백

**질문 1 · 누가, 어떤 기준으로 출시를 승인하는가**

- 차단 방식은 두 가지가 쓰입니다.
  - AI 채점 점수까지 차단 기준으로 씁니다 (Motorway: 85%·90%). 더 많은 품질 문제를 잡을 수 있지만, 점수가 흔들리면 같은 버전이 통과와 불합격을 오갈 수 있습니다 (해석).
  - 규칙 검사만 차단에 쓰고, AI 채점 점수는 추세 관찰에 씁니다 (삼성 원문의 권고). 판정은 안정적이지만 답변 품질 문제는 사람이 추세를 보고 판단해야 합니다 (해석).
- 역할 분담: AWS의 [플랫폼 청사진](https://aws.amazon.com/blogs/machine-learning/building-an-agentic-ai-platform-on-amazon-bedrock-agentcore/)은 관문 구조는 플랫폼 팀이 정하고, 각 팀은 시험 문항과 기준 점수를 채우는 분담을 권합니다.
- 남은 공백: 위험 등급별 통과 점수를 공개한 자료는 찾지 못했습니다. 각 조직이 정해야 합니다.

**질문 2 · 만든 곳과 방식이 다른 에이전트를 같은 기준으로 평가할 수 있는가**

- 평가 체계는 개발 도구와 상관없이 하나로 둡니다. Amazon은 어떤 개발 도구로 만든 에이전트든 같은 공용 평가 체계로 평가합니다.
- 에이전트를 평가 체계에 연결하는 방식은 두 가지입니다 (해석).
  - **밖에서 시험**: 에이전트의 접속 주소만 받아 시험 질문을 보내고 답을 채점합니다. 내부 구조를 몰라도 되지만, 중간 과정(어떤 도구를 불렀는지)은 볼 수 없습니다. 예: GovTech Litmus
  - **실행 기록으로 채점**: 에이전트가 남긴 실행 기록을 공통 형식으로 받아 채점합니다. 중간 과정까지 볼 수 있지만, 각 팀이 기록을 같은 형식으로 남겨야 합니다. 예: LinkedIn
- 제품 현황 (2026년 11월 기준)
  - Microsoft는 AWS·GCP 에이전트의 실행 기록을 받아 평가하는 기능을 정식 출시(GA)했습니다 ([Azure Monitor 발표](https://techcommunity.microsoft.com/blog/azureobservabilityblog/agent-observability-in-azure-monitor-at-ignite-2026/4573966)).
  - AWS의 외부 에이전트 호출 평가는 미리 보기(Preview) 단계입니다 ([AgentCore 문서](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/dataset-evaluations.html)).
- 접근: 평가 도구를 고르기 전에 팀 공통 제출물(시험용 접속 주소, 실행 기록 형식, 용도·위험 등급 신청서)부터 정합니다 (해석).
- 남은 공백: 조사한 AWS 블로그 사례는 모두 AWS 안에서 운영되는 에이전트였습니다. 다른 클라우드나 외부 제품의 에이전트를 평가한 사례는 찾지 못했습니다.

**질문 3 · 수십 개로 늘면 평가를 어떻게 운영하는가**

- 깊은 평가는 출시 전에 하고, 운영 중에는 일부만 골라 채점합니다. Motorway는 운영 중 대화의 1~5%만 채점합니다.
- 남은 공백: 등록부의 승인 조건에 평가 점수를 묶은 사례는 이번 조사에서 찾지 못했습니다. 경신홀딩스도 등록부 승인과 평가 점수가 분리되어 있습니다.

**질문 4 · 평가를 맡은 AI의 판정을 믿을 수 있는가**

- 사례에서 확인된 장치는 네 가지입니다.
  - 평가자를 쓰기 전에 먼저 시험합니다 (Smarsh).
  - 평가 데이터와 정답 표시를 점검합니다 (IGAWorks, Property Finder).
  - 만드는 AI와 검사하는 AI를 나누고, 반복 실패는 사람에게 넘깁니다 (매경AX).
  - 판정마다 근거를 제시하게 합니다 (Standard Bank, Smarsh).

## 4. 평가 체계 설계 전에 할 일

이 장은 모두 이 문서의 제안입니다.

- **먼저 읽을 사례**: Standard Bank (승인 관문), Motorway (자동 차단 관문), IGAWorks (평가 데이터 검증), 경신홀딩스 (등록부)
- **먼저 정리할 것**
  - 에이전트별로 만든 곳(클라우드, 개발 도구, 외부 제품)과 유형(콘텐츠 생성, 분석, 메일 발송·결제처럼 외부에 실제 행동을 하는 실행형)
  - 시험용 접속 주소와 실행 기록을 제공할 수 있는지
  - 출시 승인 주체와 위험 등급
  - 사례의 수치는 회사 발표이므로 자기 데이터로 다시 확인합니다.
- **작게 시작**: 에이전트 1개로 "평가 에이전트의 시험·증거 수집·채점 → 기준 미달 차단 → 사람 승인"을 처음부터 끝까지 한 번 돌려 봅니다. 평가 체계와 다른 곳에서 만든 에이전트로 해 보면 연결 방식까지 함께 검증할 수 있습니다. 측정할 것은 심사 시간, 평가 에이전트의 판정 정확도, 1회 평가 비용입니다. AWS 청사진도 "대표 업무 단위 하나로 먼저 입증"을 권합니다.
- **평가자 검증 먼저**: 업무 전문가가 정답을 붙인 작은 시험 세트와 일부러 틀린 답안을 준비해, 평가 에이전트가 결함을 잡는지 먼저 확인합니다.

## 5. 출처

**AWS Machine Learning Blog**

- [How Standard Bank Group automates AI risk assessment for generative AI](https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/) (2026-11-20)
- [Evaluating AI Agents: A production blueprint with Strands and AgentCore](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-a-production-blueprint-with-strands-and-agentcore/) (2026-07-23)
- [Building trust in AI agents: A production-ready evaluation framework with Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/building-trust-in-ai-agents-a-production-ready-evaluation-framework-with-amazon-bedrock-agentcore/) (2026-10-16)
- [Evaluating AI agents: Real-world lessons from building agentic systems at Amazon](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-real-world-lessons-from-building-agentic-systems-at-amazon/) (2026-02-18)
- [Reimagine marketing at Volkswagen Group with generative AI](https://aws.amazon.com/blogs/machine-learning/reimagine-marketing-at-volkswagen-group-with-generative-ai/) (2026-03-30)
- [Fix evaluation bias to unlock better models on Amazon Bedrock](https://aws.amazon.com/blogs/machine-learning/fix-evaluation-bias-to-unlock-better-models-on-amazon-bedrock/) (2026-10-27)
- [Building an Agentic AI Platform on Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/building-an-agentic-ai-platform-on-amazon-bedrock-agentcore/) (2026-10-28)

**AWS Architecture Blog**

- [Automating agentic AI Well-Architected reviews with the AWS Agentic AI Lens](https://aws.amazon.com/blogs/architecture/automating-agentic-ai-well-architected-reviews-with-the-aws-agentic-ai-lens/) (2026-10-28)

**AWS 기술 블로그 (AWS Korea Tech Blog)**

- [Amazon Bedrock AgentCore로 멀티 데이터소스 자연어 질의 에이전트를 프로덕션에 배포하기](https://aws.amazon.com/ko/blogs/tech/amazon-bedrock-agentcore-multi-datasource-nlp-agent-production/) (2026-08-31)
- [매경AX의 생성형 AI 기반 오디오 팟캐스트 자동 생성 시스템 도입 여정](https://aws.amazon.com/ko/blogs/tech/genai-audio-podcast-with-maekyungax/) (2025-11-27)
- [경신홀딩스의 AX 도입을 위한 에이전트 플랫폼 구축](https://aws.amazon.com/ko/blogs/tech/ks-ax-ai-platform-with-bedrock-agentcore/) (2026-10-06)
- [아이지에이웍스 클레어의 Agentic AI PoC 여정](https://aws.amazon.com/ko/blogs/tech/igaworks-claire-agentic-agent-with-amazon-bedrock-agentcore-part-1/) (2026-10-26)

**다른 회사·제품 문서**

- [GovTech Litmus & Sentinel 소개 자료 (PDF)](https://isomer-user-content.by.gov.sg/22/6c4f97dc-3b8b-4701-8592-cd12d72012dd/20250916_Litmus%20and%20Sentinel%20one%20pager.pdf) (2025-09-16)
- [AI Applications in Government: Use Cases & Public Services, GovTech Singapore](https://www.tech.gov.sg/technews/how-govtech-uses-ai-to-enhance-digital-public-services/) (확인일 2026-11-27)
- [Governing AI agents at scale: Lessons from our journey at Microsoft, Microsoft Inside Track](https://www.microsoft.com/insidetrack/blog/governing-ai-agents-at-scale-lessons-from-our-journey-at-microsoft/) (2026-05-21)
- [The LinkedIn Generative AI Application Tech Stack: Extending to Build AI agents](https://news.linkedin.com/2025/linkedin-s-ai-stack--expanding-to-build-tomorrow-s-agents) (2025-09-10)
- [Agent observability in Azure Monitor at Ignite 2026](https://techcommunity.microsoft.com/blog/azureobservabilityblog/agent-observability-in-azure-monitor-at-ignite-2026/4573966) (2026-11)
- [Amazon Bedrock AgentCore: Dataset evaluation 문서](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/dataset-evaluations.html) (확인일 2026-11-27)
