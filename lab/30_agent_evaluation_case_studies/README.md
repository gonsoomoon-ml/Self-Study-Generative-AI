# 에이전트 출시 전 평가, 다른 회사는 어떻게 했나: 고객 사례 요약

기준일 2026-11-27 · 비즈니스·기획 담당자용 요약

## 배경

**AI 에이전트가 PoC를 넘어 확산되는 단계**

- 많은 기업이 AI 에이전트 PoC를 마치고 여러 부서·사업부로 확산을 준비하고 있습니다.
- 이 단계에서 공통으로 부딪히는 상황은 다음과 같습니다.
  - 에이전트가 부서마다 서로 다른 클라우드와 개발 도구로 만들어집니다.
  - 에이전트 수가 몇 개에서 수십 개로 빠르게 늘어납니다.
  - 출시 전에 품질과 안전을 확인할 공통 기준과 승인 절차가 아직 없습니다.
  - 사람이 하나씩 평가하기 어려워, 평가 자체를 AI·에이전트에게 맡기려 합니다 ("에이전트를 평가하는 에이전트").

**이 문서의 목적**

- 출시 전 평가 체계를 설계하기 전에 참고할 수 있도록, 비슷한 문제를 먼저 푼 회사들의 공개 사례를 정리했습니다.
- 사례는 다음 네 가지 질문을 기준으로 골랐습니다.
  1. 여러 팀이 만든 에이전트를 출시 전에 누가, 어떤 기준으로 승인하는가
  2. 서로 다른 클라우드에 있는 에이전트를 어떻게 같은 기준으로 평가하는가
  3. 에이전트가 수십 개로 늘면 평가를 어떻게 운영하는가
  4. 평가를 맡은 AI·에이전트의 판정을 믿을 수 있는가
- 에이전트 도입과 확산을 검토하는 비즈니스·기획 담당자를 위해, 기술 배경 없이 읽을 수 있게 썼습니다.

**조사 범위와 읽는 법**

- 범위: AWS Machine Learning Blog, AWS Architecture Blog, AWS 기술 블로그(Korea)의 2025~2026년 글 중 위 질문에 가장 가까운 고객 사례 11편과 AWS 밖 사례 3건
- 구성: 1장 요약 → 2장 사례 비교표 → 3장 사례 상세 → 4장 네 가지 질문에 대한 시사점 → 5장 평가 체계 설계 전에 할 일 → 6장 출처
- 표기: (고객 보고) 회사가 밝힌 수치로 독립 검증 없음 · (AWS 자체 보고) AWS·Amazon이 자기 시스템에 대해 밝힌 수치 · (자사 발표) 회사 블로그 내용 · (스니펫) 검색 요약만 확인 · (추론) 이 문서의 해석 · (제안) 이 문서의 제안
- 그림: 원문 그림 6장은 출처를 밝혀 인용했습니다. 

## 1. 요약

**한 줄 결론**: 공개 사례에서 AI·에이전트는 시험, 증거 수집, 1차 채점을 맡고, 출시 결정은 규칙 검사와 사람이 내립니다. 서로 다른 클라우드의 에이전트를 한 기준으로 평가한 공개 사례는 아직 없습니다.

**네 가지 질문에 대한 답**

| 질문 | 사례가 보여 준 답 | 대표 사례 |
|---|---|---|
| 1. 누가, 어떤 기준으로 출시를 승인하나 | 규칙 검사와 기준 점수로 미달 버전을 자동 차단하고, 최종 승인은 위원회나 담당자가 합니다. | Standard Bank, Motorway, AWS 영업 지원, 삼성 스마트 TV |
| 2. 다른 클라우드의 에이전트를 같은 기준으로 평가할 수 있나 | 공개 사례는 모두 한 클라우드 안에서 평가했습니다. 시험용 접속 주소와 실행 기록 같은 공통 제출물을 먼저 정하는 방식이 가장 가깝습니다 (추론). | GovTech Litmus (AWS 밖 사례) |
| 3. 수십 개로 늘면 어떻게 운영하나 | 공용 평가 체계와 에이전트 등록부로 관리합니다. 평가 점수를 승인 조건에 연결한 사례는 아직 없습니다. | Amazon 내부, 경신홀딩스 |
| 4. AI 평가자의 판정을 믿을 수 있나 | 최종 결정은 맡기지 않습니다. 평가자를 먼저 시험하고, 평가 데이터를 점검하고, 만드는 AI와 검사하는 AI를 나눕니다. | Smarsh, IGAWorks, Property Finder, 매경AX |

**블로그 11편 한 줄 요약** (결과 수치는 모두 회사 자체 보고입니다. 자세한 내용은 3장에 있습니다.)

*출시 전에 승인하는 관문*

1. [Standard Bank Group](https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/) (은행): 에이전트가 증거를 모으고 AI가 채점하며, 출시 승인은 위원회가 합니다. **심사 2주 → 약 2시간**
2. [Motorway](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-a-production-blueprint-with-strands-and-agentcore/) (영국 중고차 경매): 3개 층의 기준 점수 중 하나라도 미달이면 배포를 차단합니다. **오답 8건 중 1건 → 50건 중 1건**
3. [AWS 영업 지원 에이전트](https://aws.amazon.com/blogs/machine-learning/building-trust-in-ai-agents-a-production-ready-evaluation-framework-with-amazon-bedrock-agentcore/) (AWS 내부): 배포마다 고위험 문항을 시험하고, 이전 버전보다 나빠지면 차단합니다. **통과율 93% → 96%**
4. [삼성 스마트 TV 앱 데이터 에이전트](https://aws.amazon.com/ko/blogs/tech/amazon-bedrock-agentcore-multi-datasource-nlp-agent-production/) (전자): 코드를 바꿀 때마다 자동 평가해 답변 누락 같은 "조용한 실패"를 잡습니다. **정확도 0.75 → 0.90**

*평가를 AI·에이전트가 맡는 방식*

5. [Smarsh](https://aws.amazon.com/blogs/architecture/automating-agentic-ai-well-architected-reviews-with-the-aws-agentic-ai-lens/) (규제 산업 소프트웨어): Claude skill이 출시 전 검토 150개 항목을 증거와 함께 판정하고, 사람이 검증합니다. **검토 며칠 → 몇 시간**
6. [매경AX](https://aws.amazon.com/ko/blogs/tech/genai-audio-podcast-with-maekyungax/) (언론): 별도 검사 모델이 대본을 기사와 대조하고, 반복 실패는 담당자가 검토합니다. **4주 만에 운영 시작**

*여러 에이전트를 중앙에서 관리*

7. [Amazon 내부](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-real-world-lessons-from-building-agentic-systems-at-amazon/) (전자상거래): 수천 개 사내 에이전트에 공용 평가 체계와 가상 고객 시험을 적용합니다. **성과 수치 미공개**
8. [경신홀딩스](https://aws.amazon.com/ko/blogs/tech/ks-ax-ai-platform-with-bedrock-agentcore/) (자동차 부품 제조): 등록부에서 에이전트를 승인하고, 에이전트별로 일괄 AI 채점합니다. **점수는 승인 조건이 아님**

*마케팅·브랜드 품질 평가*

9. [IGAWorks 클레어](https://aws.amazon.com/ko/blogs/tech/igaworks-claire-agentic-agent-with-amazon-bedrock-agentcore-part-1/) (마케팅 데이터 플랫폼): 마케터용 분석 에이전트의 첫 평가 실패 대부분이 평가 데이터 결함이었습니다. **수정 후 응답 시간 약 60% 단축**
10. [Volkswagen Group](https://aws.amazon.com/blogs/machine-learning/reimagine-marketing-at-volkswagen-group-with-generative-ai/) (자동차 마케팅): 생성 이미지를 브랜드 가이드라인 기준으로 AI가 채점하고, 브랜드 전용 채점 모델로 발전시켰습니다. **정량 성과 미공개**

*평가 자체가 틀린 경우의 교훈*

11. [Property Finder](https://aws.amazon.com/blogs/machine-learning/fix-evaluation-bias-to-unlock-better-models-on-amazon-bedrock/) (부동산 플랫폼, 이미지 분류 모델): 정답 라벨의 96.8%가 기존 모델 출력이라 새 모델이 모두 나빠 보였습니다. **정답 재작성 후 정확도 0.55 → 0.81**

## 2. 사례 비교표

| 회사                   | 업종          | 무엇을 평가했나            | 평가 방식                         | 결과 수치                             | 출처                                                                                                                                                              |
| -------------------- | ----------- | ------------------- | ----------------------------- | --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Standard Bank Group  | 은행          | 생성형 AI 앱 출시 전 위험 심사 | 에이전트가 증거 수집 → AI 채점 → 위원회 승인  | 2주 → 약 2시간 (고객 보고)                | [AWS ML Blog](https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/)                            |
| Motorway             | 영국 중고차 경매   | 딜러용 검색 에이전트         | 3개 층 기준 점수, 하나라도 미달이면 차단      | 오답 1/8 → 1/50 (고객 보고)             | [AWS ML Blog](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-a-production-blueprint-with-strands-and-agentcore/)                            |
| AWS 영업 지원 에이전트       | AWS 내부 영업   | 매출·고객 분석 에이전트       | 고위험 문항 배포마다 시험 + 200문항 관문     | 통과율 93% → 96% (AWS 자체 보고)         | [AWS ML Blog](https://aws.amazon.com/blogs/machine-learning/building-trust-in-ai-agents-a-production-ready-evaluation-framework-with-amazon-bedrock-agentcore/) |
| 삼성 스마트 TV 앱 데이터 에이전트 | 전자          | 자연어 데이터 질의 에이전트     | 코드 변경마다 자동 평가, 미달이면 차단        | 정확도 0.75 FAIL → 0.90 PASS (고객 보고) | [AWS 기술 블로그](https://aws.amazon.com/ko/blogs/tech/amazon-bedrock-agentcore-multi-datasource-nlp-agent-production/)                                              |
| Smarsh               | 규제 산업 소프트웨어 | 에이전트 서비스 출시 전 검토    | Claude가 150개 항목 판정, 사람 검증     | 며칠 → 몇 시간 (고객 보고)                 | [AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/automating-agentic-ai-well-architected-reviews-with-the-aws-agentic-ai-lens/)                 |
| 매경AX                 | 언론          | 뉴스 → 팟캐스트 대본        | 별도 검사 모델이 기사와 대조, 반복 실패는 사람에게 | 4주 만에 운영 (고객 보고)                  | [AWS 기술 블로그](https://aws.amazon.com/ko/blogs/tech/genai-audio-podcast-with-maekyungax/)                                                                         |
| Amazon 내부            | 전자상거래       | 수천 개 사내 에이전트        | 공용 평가 체계 + 가상 고객 시험 + 사람 감사   | 성과 수치 미공개                         | [AWS ML Blog](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-real-world-lessons-from-building-agentic-systems-at-amazon/)                   |
| 경신홀딩스                | 자동차 부품 제조   | 사내 에이전트·도구·스킬       | 등록부 승인 + 관리자 일괄 AI 채점         | 수치 없음, 점수는 승인 조건 아님               | [AWS 기술 블로그](https://aws.amazon.com/ko/blogs/tech/ks-ax-ai-platform-with-bedrock-agentcore/)                                                                    |
| IGAWorks 클레어         | 마케팅 데이터 플랫폼 | 마케터용 분석 에이전트        | 시험 시나리오를 배포된 에이전트에 돌려 AI 채점   | 첫 실패 대부분이 평가 데이터 결함 (고객 보고)       | [AWS 기술 블로그](https://aws.amazon.com/ko/blogs/tech/igaworks-claire-agentic-agent-with-amazon-bedrock-agentcore-part-1/)                                          |
| Volkswagen Group     | 자동차 마케팅     | 생성 마케팅 이미지          | 브랜드 가이드별 AI 채점 → 브랜드 전용 채점 모델 | 정량 성과 미공개                         | [AWS ML Blog](https://aws.amazon.com/blogs/machine-learning/reimagine-marketing-at-volkswagen-group-with-generative-ai/)                                        |
| Property Finder      | 부동산 플랫폼     | 이미지 분류 모델 (에이전트 아님) | 전문가가 정답을 새로 붙여 모델 비교          | 라벨 96.8%가 기존 모델 출력 (고객 보고)        | [AWS ML Blog](https://aws.amazon.com/blogs/machine-learning/fix-evaluation-bias-to-unlock-better-models-on-amazon-bedrock/)                                     |

## 3. 사례 상세

### 3.1 출시 전에 승인하는 관문

**Standard Bank Group** · 은행 · AWS ML Blog, 2026-11-20

- **문제**: 생성형 AI 앱마다 위험 위원회 승인 필요. 사람이 문서를 읽고 직접 시험해 심사가 가장 느린 단계였습니다.
- **한 일**: 사전 평가 에이전트가 코드·문서에서 증거를 찾아 심사 질문 약 40개에 미리 답함 → 앱을 주제 밖·변형 질문으로 직접 시험 → AI 채점 (LLM-as-a-judge)이 은행 정책 포함 300개 이상 문항으로 채점 → 표준 보고서. 승인은 위원회 유지.
- **결과**: 수작업 2주 → 약 2시간 (6건), 보완 후 위험 점수 14% 개선 (고객 보고).
- **시사점**: "에이전트가 증거를 만들고 사람이 승인"하는 출시 관문의 가장 가까운 선례.

![Standard Bank Group의 자동 AI 위험 평가 파이프라인](img/standard-bank__risk-assessment-architecture.png)

**그림 — 증거 수집에서 위원회 승인까지.** 사전 평가 에이전트가 증거를 모으고, 질문 생성 → 앱 시험 → AI 채점 → 보고서 순으로 돕니다. 결과는 위원회 승인 관문과 개발팀 보완 목록으로 갑니다. 출처: "How Standard Bank Group automates AI risk assessment for generative AI", AWS Machine Learning Blog, 2026-11-20, [링크](https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/)

**Motorway** · 영국 온라인 중고차 경매 · AWS ML Blog, 2026-07-23

- **문제**: 딜러 최대 8,000명이 쓰는 검색 에이전트가 그럴듯하지만 틀린 결과를 냈습니다. 오답 8건 중 1건, 월 장애 12건.
- **한 일**: 3개 층 기준 점수, 하나라도 미달이면 배포 차단. 가상 사용자와 여러 턴 대화로 사전 시험 (사용자 시뮬레이션). 출시 직전 실제 트래픽 복사본으로 4시간 이상 병행 시험 (shadow mode), 운영 중 1~5%만 표본 채점.
- **결과**: 오답 8건 중 1건 → 50건 중 1건, 작업 완료율 82% → 96%, 월 장애 12 → 2건, 문제 발견 몇 시간 → 몇 분 (고객 보고).
- **시사점**: "규칙 검사 + AI 채점 + 하나라도 실패하면 차단"은 사업부 공통 관문의 표준형이 될 수 있습니다.

![Motorway의 3계층 빌드 타임 평가 프레임워크](img/motorway__three-layer-eval-thresholds.png)

**그림 — 층별 기준 점수와 자동 차단.** 도구 사용은 규칙 검사로 95% 초과, 추론과 답변 품질은 AI 채점으로 각각 85%·90% 초과. 하나라도 미달이면 차단 (Block), 모두 통과해야 배포 (Deploy). 출처: "Evaluating AI Agents: A production blueprint with Strands and AgentCore", AWS Machine Learning Blog, 2026-07-23, [링크](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-a-production-blueprint-with-strands-and-agentcore/)

**AWS 영업 지원 에이전트** · AWS 내부 영업 조직 · AWS ML Blog, 2026-10-16

- **문제**: 출시 전 시험에서 매출 "$410.08"을 "$410.08 Million"으로 답하는 등 유창하지만 틀린 답. 데이터·도구·지시문 변경이 어긋난 구간에서는 통과율 78% → 38%.
- **한 일**: 고위험 핵심 문항 15건 (sentinel set)을 배포마다 시험, 품질 하락·안전 위반이면 즉시 차단. 최종 관문 200문항은 직전 버전보다 나쁘거나, 운영 버전을 못 넘거나, 미달 문항이 많으면 자동으로 닫힙니다.
- **결과**: 3개월간 통과율 93% → 96%, 근거 없는 답 (환각) 1만 건당 138 → 52 미만 (AWS 자체 보고). 다른 고객 데이터를 돌려주던 변경을 운영 전에 차단.
- **시사점**: 평균 점수 하나가 아니라 "이전 버전 대비 + 문항별 하한"으로 봐야 숨은 저하가 잡힙니다.

**삼성 스마트 TV 앱 데이터 에이전트** · 전자 (200여 개국 TV 앱 서비스) · AWS 기술 블로그, 2026-08-31

- **문제**: 데이터 질의 에이전트를 운영에 올려야 했지만, 수동 테스트뿐이고 품질 기준이 없었습니다.
- **한 일**: 코드 변경마다 자동 평가, 미달이면 배포 차단 (CI 연동). 권장 구성: 흔들리지 않는 규칙 검사 (도구 호출 순서 등)는 차단 기준, AI 채점 점수는 추세 관찰용.
- **결과**: 도구는 맞게 불렀지만 답변에 결과를 빠뜨린 "조용한 실패"를 사람 검토 없이 잡았습니다. 평균 정확도 0.75 FAIL → 지시문 수정 후 0.90 PASS (고객 보고).
- **시사점**: 차단은 규칙으로 해야 AI 점수 변동에 출시 판정이 흔들리지 않습니다.

![삼성 스마트 TV 데이터 에이전트의 CI 평가 실패 결과](img/samsung-tv__ci-eval-fail.png)

**그림 — 관문이 "조용한 실패"를 잡은 화면.** 에이전트가 도구로 앱 23개 목록을 받고도 답변에 넣지 않아 해당 문항 0점, 평균 0.75로 판정 FAIL. 출처: "Amazon Bedrock AgentCore로 멀티 데이터소스 자연어 질의 에이전트를 프로덕션에 배포하기", AWS 기술 블로그 (AWS Korea Tech Blog), 2026-08-31, [링크](https://aws.amazon.com/ko/blogs/tech/amazon-bedrock-agentcore-multi-datasource-nlp-agent-production/)

### 3.2 평가를 AI·에이전트가 맡는 방식

**Smarsh** · 규제 산업 소프트웨어 · AWS Architecture Blog, 2026-10-28

- **문제**: "모든 에이전트 솔루션은 고객에게 가기 전 아키텍처 검토 통과"가 내부 규칙. 모범 사례 150개를 사람이 보면 며칠.
- **한 일**: 검토 기준·판정 규칙을 재사용 가능한 Claude 작업 지침 묶음 (Claude skill)으로 만들었습니다. 저장소를 읽기만 하며 항목마다 증거를 인용해 판정, 증거가 없으면 "검토 안 함". 결과는 사람이 검증할 초안.
- **결과**: 며칠 → 몇 시간 만에 150개 항목 초안, 인증이 꺼진 진입 지점 등 고위험 공백 발견. 쓰기 전 가짜 저장소 2개로 평가 기능부터 시험: 사용 시 16/16 통과, 미사용 시 8/16 (고객 보고).
- **시사점**: 평가 에이전트를 재사용 가능한 검토 기능으로 만들고, 쓰기 전에 그 자체를 시험합니다.

![Smarsh의 자동 Well-Architected 검토 흐름](img/smarsh__agentic-lens-review-flow.png)

**그림 — 평가 기능을 재사용 skill로 만들고 사람이 검증.** Claude skill이 저장소의 문서·인프라 코드·테스트를 읽기 전용으로 조사해 항목마다 증거를 달아 판정합니다. 초안은 아키텍트가 검증하고, 보완 목록은 출시 관문으로 넘어갑니다. 출처: "Automating agentic AI Well-Architected reviews with the AWS Agentic AI Lens", AWS Architecture Blog, 2026-10-28, [링크](https://aws.amazon.com/blogs/architecture/automating-agentic-ai-well-architected-reviews-with-the-aws-agentic-ai-lens/)

**매경AX** · 언론 · AWS 기술 블로그, 2025-11-27

- **문제**: 뉴스로 팟캐스트 대본을 자동 생성할 때 기사에 없는 내용·수치 왜곡 (환각)이 최대 위험.
- **한 일**: 만드는 모델과 검사하는 모델을 분리. 검사 모델이 대본을 사실 단위로 쪼개 기사와 대조해 "뒷받침됨 / 모순" 판정 (예: 금융 지표 "0.25%p" → "약 0.3%p"는 모순). 문제 대사만 최대 2회 재생성, 그래도 실패하면 자동 생성에서 빼고 담당자 검토.
- **결과**: 4주 만에 운영, 에피소드 1편 약 30분 (고객 보고). 교훈: 100% 자동화보다 핵심 지점의 사람 개입이 신뢰성·효율 모두 나았습니다.
- **시사점**: "만드는 AI ≠ 검사하는 AI, 반복 실패는 사람에게"는 마케팅 콘텐츠 검수에 그대로 쓸 수 있습니다.

### 3.3 여러 에이전트를 중앙에서 관리

**Amazon 내부** · 전자상거래 · AWS ML Blog, 2026-02-18

- **문제**: 2025년 이후 조직 전반에서 수천 개 에이전트. 최종 답만 보는 평가로는 실패 원인을 모르고, 개발 도구마다 평가 방식이 달랐습니다.
- **한 일**: 어떤 개발 도구로 만든 에이전트든 쓰는 공용 평가 체계 (최종 답변·구성 요소·모델 3층 지표). 익명화한 과거 문의를 바탕으로 가상 고객 (LLM 페르소나)이 고객 서비스 에이전트의 의도 파악을 시험. 도구 설명 형식을 조직 공통 표준으로 통일. 평가 결과 일부는 사람이 정기 감사.
- **결과**: 성과 수치 미공개, "수천 개 에이전트" 규모만 밝힘 (AWS 자체 보고).
- **시사점**: 에이전트가 수십 개로 늘면 사업부마다 평가를 따로 만들지 말고, 공용 평가 체계 위에 사업부 지표를 더합니다.

**경신홀딩스** · 자동차 부품 제조 · AWS 기술 블로그, 2026-10-06

- **문제**: 구성원이 직접 에이전트·도구를 만들기 시작. 무엇이 있는지 찾고 누가 승인해 공개할지 정할 장치가 필요했습니다.
- **한 일**: 에이전트·도구·스킬 등록부 (레지스트리): 초안 → 제출 → 승인·반려 → 폐기, 상태는 관리자만 변경, 승인된 것만 검색에 노출. 관리자가 에이전트별 최근 대화를 골라 일괄 AI 채점, 실패 원인 묶음·개선 권고를 받습니다.
- **결과**: 점수로 먼저 고칠 에이전트를 비교. 단 **평가 점수는 승인 조건이 아닙니다**. 채점은 비용 때문에 관리자가 누를 때만 실행.
- **시사점**: 등록부와 평가는 한국 사례로 이미 있습니다. 남은 과제는 "평가 통과 = 승인 조건" 연결입니다.

![경신홀딩스 에이전트 플랫폼의 배치 평가 화면](img/kyungshin__batch-evaluation-screen.png)

**그림 — 관리자가 에이전트 하나를 골라 일괄 채점하는 화면.** 대화 20개, 평가 항목 9개를 골라 실행합니다. 안내문은 "판정 모델 호출마다 요금이 붙어 관리자가 누를 때만 채점"한다고 적고, 결과는 항목별 점수 막대 (간결성 45점, 도움 정도 86점, 나머지 100점)입니다. 출처: "경신홀딩스의 AX 도입을 위한 에이전트 플랫폼 구축: Amazon Bedrock AgentCore로 사내 데이터를 연결하고 에이전트를 운영하기", AWS 기술 블로그 (AWS Korea Tech Blog), 2026-10-06, [링크](https://aws.amazon.com/ko/blogs/tech/ks-ax-ai-platform-with-bedrock-agentcore/)

### 3.4 마케팅·브랜드 품질 평가

**IGAWorks 클레어** · 마케팅 데이터 플랫폼 (CDP·CRM 디파이너리) · AWS 기술 블로그, 2026-10-26

- **문제**: SQL을 모르는 마케터의 질문 ("최근 30일 연령대별 매출")에 쿼리를 만들어 답하는 분석 에이전트. 고정된 흐름으로는 늘어나는 질문 유형을 감당하지 못했습니다.
- **한 일**: 약 1개월 PoC를 "평가 주도 개선"으로 운영. 여러 턴 시나리오와 판정 기준을 담은 시험 세트를 배포된 에이전트에 돌려 AI가 목표 달성률·정확성·도움 정도 채점. 판정 기준은 고정 숫자가 아닌 "답의 수치가 실제 실행한 쿼리 결과와 일치" 같은 과정 기준.
- **결과**: 수동 테스트는 통과했는데 첫 목표 달성률 절반 미만. 원인 대부분은 평가 데이터 결함 (시점마다 바뀌는 숫자를 정답으로 고정 등). 평가 체계 수정 후 단일 질문 시나리오 전부 통과, 응답 시간 약 60% 단축 (고객 보고).
- **시사점**: 마케터용 에이전트를 평가하기 전에 평가 데이터부터 검증합니다.

![IGAWorks 클레어의 AgentCore 평가 결과 예시](img/igaworks__eval-result-example.png)

**그림 — 한국어 판정 기준을 AI가 하나씩 확인한 채점 결과 예시.** 대화 25개, 목표 달성률 0.96. "'지난달'을 직전 달력월로 해석", "매출 수치가 실제 실행한 쿼리 결과와 일치" 등 기준 3개를 확인한 설명이 붙어 있습니다. 출처: "아이지에이웍스 클레어의 Agentic AI PoC 여정: Amazon Bedrock AgentCore로 설계하고 평가하기", AWS 기술 블로그 (AWS Korea Tech Blog), 2026-10-26, [링크](https://aws.amazon.com/ko/blogs/tech/igaworks-claire-agentic-agent-with-amazon-bedrock-agentcore-part-1/)

**Volkswagen Group** · 자동차 마케팅 (10개 브랜드) · AWS ML Blog, 2026-03-30

- **문제**: 생성 차량 이미지 수백~수천 장의 브랜드별 가이드라인 준수를 사람이 다 볼 수 없었습니다. 기존 화질 지표는 틀린 부품을 못 잡았습니다.
- **한 일**: 이미지를 이해하는 AI 모델 (VLM)이 휠·그릴 등 부품별로 1~5점 채점하고, 브랜드 가이드라인 (색, 연출, 지역 규제 등) 준수도 채점. 이후 가이드라인에 맞는·어긋나는 합성 예시 각 1,000개로 Amazon Nova Pro를 브랜드 전용 채점 모델로 추가 학습.
- **결과**: 정량 성과 미공개. 영국용 이미지의 독일식 번호판을 2/5점으로 잡은 예를 들고, 10개 브랜드별 채점 모델로 넓힐 수 있다고 밝힘 (고객 보고).
- **시사점**: 사업부·브랜드마다 기준이 다르면 공통 채점 틀 위에 브랜드별 기준·채점 모델을 얹습니다.

### 3.5 평가 자체가 틀린 경우의 교훈

**Property Finder** · 부동산 플랫폼 · AWS ML Blog, 2026-10-27 · 이미지 분류 모델 (에이전트 아님)

- **문제**: 더 싼 모델로 바꾸려 했는데 모든 대안이 나빠 보임. 정답 라벨의 96.8%가 기존 모델 예측을 그대로 쓴 것, 즉 기존 모델을 닮을수록 점수가 높은 순환 평가였습니다.
- **한 일**: 전문가가 기존 모델 출력을 보지 않고 이미지 356장에 정답을 새로 붙임. 조정용·최종 비교용 세트 분리.
- **결과**: 바꾼 모델의 개발 세트 정확도 0.55 → 0.81, 비용 약 86% 절감 (추정), 응답 지연 40~60% 감소 (고객 보고).
- **시사점**: 사업부가 가져온 정답 세트가 기존 시스템 출력에서 나왔는지 먼저 확인합니다.

### 3.6 다른 회사 사례 (AWS 블로그 밖)

- **GovTech Singapore Litmus** (싱가포르 정부 기술청, 2025-09-16 소개 자료): 기관 AI 앱을 **접속 주소와 API 키로 연결**하면 중앙에서 안전성 시험 (유해성·편향·허위 정보 등)을 돌려 통과/실패와 보완 조언을 줍니다. "정부 기관의 약 3분의 1이 매일 사용" (스니펫, 자체 보고). 앱 위치와 무관하게 연결돼 **여러 클라우드 환경에 가장 가까운 운영 모델**입니다 (앱 안전성 시험, 에이전트 행동 평가는 아님).
- **Microsoft Digital** (Microsoft 사내 IT, 2026-05-21, 자사 발표): 개발 도구 위험도별 4단계 통제, 사내 카탈로그 게시 전 보안·개인정보·책임 있는 AI 검토, 새 에이전트 14일 내 등록. 출시 전 평가 요건과 성과 수치는 없습니다 ("아직 측정 여정 중").
- **LinkedIn** (2025-09-10, 자사 발표): 에이전트 플랫폼을 사내 "통합 평가 플랫폼"과 연동하고 실행 기록 (트레이스)을 평가 데이터로 씁니다. 중앙 에이전트 등록부 운영. 에이전트 수·평가 수치 미공개.

## 4. 네 가지 질문에 대한 시사점

- **사업부 공통 출시 전 관문**: 공통 구조는 "규칙 검사로 즉시 차단 → AI 채점 기준 점수 → 이전 버전 대비 비교 → 사람 승인"입니다. 관문 구조는 플랫폼이 고정하고 사업부는 시험 문항과 기준 점수를 채웁니다. AWS [플랫폼 청사진](https://aws.amazon.com/blogs/machine-learning/building-an-agentic-ai-platform-on-amazon-bedrock-agentcore/)도 같은 분담을 권합니다. 위험 등급별 통과 점수를 공개한 자료는 없어 각 조직이 정해야 합니다.
- **서로 다른 클라우드**: 공개 사례는 모두 한 클라우드 안에서 평가했습니다. Microsoft는 AWS·GCP 에이전트의 실행 기록 평가를 정식 출시 (GA, 2026-11, [Azure Monitor](https://techcommunity.microsoft.com/blog/azureobservabilityblog/agent-observability-in-azure-monitor-at-ignite-2026/4573966))했고, AWS의 외부 에이전트 호출 평가는 미리 보기 (Preview, [AgentCore 문서](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/dataset-evaluations.html)) 단계입니다. 도구보다 **사업부 공통 제출물** (시험용 접속 주소, 실행 기록, 용도·위험 등급 신청서)을 먼저 정합니다. Litmus가 이 방식입니다 (추론).
- **에이전트가 수십 개로 늘 때**: 공용 평가 체계 (Amazon), 등록부 + 일괄 평가 (경신홀딩스)가 선례입니다. 깊은 평가는 출시 전에 몰고, 운영 중에는 1~5% 표본만 채점합니다 (Motorway). 평가 점수를 승인 조건에 연결한 공개 사례는 아직 없습니다 (추론).
- **평가 에이전트의 신뢰**: AI에게 최종 출시 결정을 맡긴 사례는 없습니다. 장치는 넷: 평가자 사전 시험 (Smarsh), 평가 데이터·정답 라벨 점검 (IGAWorks, Property Finder), 만드는 AI와 검사하는 AI 분리 + 반복 실패는 사람에게 (매경AX), 판정마다 근거 제시 (Standard Bank, Smarsh).
- **마케팅 특화**: 브랜드 준수·원문 대비 사실 확인처럼 기준을 글로 쓸 수 있는 항목은 AI 채점으로 자동화한 사례가 있습니다 (Volkswagen, 매경AX). 브랜드별 기준은 별도 채점 모델로 (Volkswagen), 분석형 에이전트는 "실제 조회 결과와 일치" 같은 과정 기준으로 (IGAWorks).

## 5. 평가 체계 설계 전에 할 일

- (제안) **먼저 읽을 사례**: Standard Bank (승인 관문), Motorway (자동 차단 관문), IGAWorks (마케팅 + 평가자 검증), 경신홀딩스 (한국 등록부).
- (제안) **먼저 정리할 것**: 에이전트별 클라우드와 유형 (콘텐츠 생성, 분석, 발송·예산 집행 같은 실행형), 시험용 접속 주소·실행 기록 제공 가능 여부, 출시 승인 주체와 위험 등급. 사례 수치는 회사 자체 보고이므로 자기 데이터로 다시 확인합니다.
- (제안) **작게 시작**: 에이전트 1개 (가능하면 다른 클라우드에 있는 것)로 "평가 에이전트의 시험·증거 수집·AI 채점 → 규칙 차단 → 사람 승인"을 끝까지 한 번 실행. 측정: 심사 시간, 평가 에이전트 판정 정확도, 1회 평가 비용. AWS 청사진도 "대표 업무 단위 하나로 먼저 입증"을 권합니다.
- (제안) **평가자 검증 먼저**: 업무 전문가가 정답을 붙인 소규모 시험 세트와 일부러 틀린 답안으로, 평가 에이전트가 결함을 잡는지 먼저 확인.

## 6. 출처

**AWS Machine Learning Blog**: [How Standard Bank Group automates AI risk assessment for generative AI](https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/) (2026-11-20) · [Evaluating AI Agents: A production blueprint with Strands and AgentCore](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-a-production-blueprint-with-strands-and-agentcore/) (2026-07-23) · [Building trust in AI agents: A production-ready evaluation framework with Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/building-trust-in-ai-agents-a-production-ready-evaluation-framework-with-amazon-bedrock-agentcore/) (2026-10-16) · [Evaluating AI agents: Real-world lessons from building agentic systems at Amazon](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-real-world-lessons-from-building-agentic-systems-at-amazon/) (2026-02-18) · [Reimagine marketing at Volkswagen Group with generative AI](https://aws.amazon.com/blogs/machine-learning/reimagine-marketing-at-volkswagen-group-with-generative-ai/) (2026-03-30) · [Fix evaluation bias to unlock better models on Amazon Bedrock](https://aws.amazon.com/blogs/machine-learning/fix-evaluation-bias-to-unlock-better-models-on-amazon-bedrock/) (2026-10-27) · [Building an Agentic AI Platform on Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/building-an-agentic-ai-platform-on-amazon-bedrock-agentcore/) (2026-10-28)

**AWS Architecture Blog**: [Automating agentic AI Well-Architected reviews with the AWS Agentic AI Lens](https://aws.amazon.com/blogs/architecture/automating-agentic-ai-well-architected-reviews-with-the-aws-agentic-ai-lens/) (2026-10-28)

**AWS 기술 블로그 (AWS Korea Tech Blog)**: [Amazon Bedrock AgentCore로 멀티 데이터소스 자연어 질의 에이전트를 프로덕션에 배포하기](https://aws.amazon.com/ko/blogs/tech/amazon-bedrock-agentcore-multi-datasource-nlp-agent-production/) (2026-08-31) · [매경AX의 생성형 AI 기반 오디오 팟캐스트 자동 생성 시스템 도입 여정](https://aws.amazon.com/ko/blogs/tech/genai-audio-podcast-with-maekyungax/) (2025-11-27) · [경신홀딩스의 AX 도입을 위한 에이전트 플랫폼 구축](https://aws.amazon.com/ko/blogs/tech/ks-ax-ai-platform-with-bedrock-agentcore/) (2026-10-06) · [아이지에이웍스 클레어의 Agentic AI PoC 여정](https://aws.amazon.com/ko/blogs/tech/igaworks-claire-agentic-agent-with-amazon-bedrock-agentcore-part-1/) (2026-10-26)

**다른 회사·플랫폼**: [GovTech Litmus & Sentinel 소개 자료 (PDF)](https://isomer-user-content.by.gov.sg/22/6c4f97dc-3b8b-4701-8592-cd12d72012dd/20250916_Litmus%20and%20Sentinel%20one%20pager.pdf) (2025-09-16) · [GovTech TechNews](https://www.tech.gov.sg/technews/how-govtech-uses-ai-to-enhance-digital-public-services/) (스니펫) · [Microsoft Inside Track: agent governance](https://www.microsoft.com/insidetrack/blog/governing-ai-agents-at-scale-lessons-from-our-journey-at-microsoft/) (2026-05-21) · [LinkedIn AI 기술 스택](https://news.linkedin.com/2025/linkedin-s-ai-stack--expanding-to-build-tomorrow-s-agents) (2025-09-10) · [Azure Monitor 에이전트 관측 (Ignite 2026)](https://techcommunity.microsoft.com/blog/azureobservabilityblog/agent-observability-in-azure-monitor-at-ignite-2026/4573966) · [AgentCore Dataset evaluation 문서](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/dataset-evaluations.html)
