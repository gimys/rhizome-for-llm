# 기술·AI에서의 리좀 적용 연구

## 개요

들뢰즈와 가타리의 리좀 개념이 기술, 지식 관리, AI 분야에서 어떻게 적용되고 있는지에 대한 조사 결과.

---

## 1. 리좀적 지식 관리 시스템

### Rhizome (onecommons) -- Semantic Wiki

- GitHub: [github.com/onecommons/rhizome](https://github.com/onecommons/rhizome)
- 제작: Adam Souzis; IEEE Intelligent Systems (vol. 20, no. 5)에 게재
- Semantic Web 애플리케이션을 위한 스택으로, 위키 설계 원칙을 RDF 콘텐츠에 적용
- 3계층 아키텍처: **RxPath** (RDF를 XPath로 매핑), **Raccoon** (HTTP를 RDF 스토어 액션으로 변환하는 애플리케이션 서버), **Rhizome** (사이트 전체 콘텐츠/구조/메타데이터를 편집 가능한 RDF로 노출하는 CMS)
- W3C 포지션 페이퍼: [w3.org/2001/sw/Europe/events/foaf-galway/papers/pp/rhizome_position_paper/](https://www.w3.org/2001/sw/Europe/events/foaf-galway/papers/pp/rhizome_position_paper/)

### katnykiel/rhizome -- 리좀적 제텔카스텐 CLI

- GitHub: [github.com/katnykiel/rhizome](https://github.com/katnykiel/rhizome)
- 비구조화된 노트를 "수동적으로 원자화"하고 "능동적으로 새로운 연결을 합성"하는 Python CLI 도구
- Ollama를 통한 로컬 LLM 사용: `deepseek-r1:8b` (텍스트 분석), `embeddinggemma` (의미적 유사성)
- 두 가지 산출물: **chunks** (출처 귀속이 있는 원자적 아이디어)와 **plateaus** (여러 chunk를 연결하는 합성된 지식 -- 들뢰즈의 용어를 명시적으로 참조)
- PyPI: `rhizome-cli`

### rhizome-ai -- 그래프 데이터베이스

- GitHub: [github.com/rhizome-ai](https://github.com/rhizome-ai)
- Apache AGE (A Graph Extension)의 포크를 관리, PostgreSQL에 그래프 데이터베이스 기능 제공

---

## 2. 리좀 철학에서 영감을 받은 비위계적 데이터 구조

### 지식 그래프와 리좀

Synaptica의 "[Knowledge Graphs and Their Punk Rhizomatics](https://synaptica.com/knowledge-graphs-and-their-punk-rhizomatics/)":

- 지식 그래프는 "비위계적이고 비선형적인 문자열과 사물의 상호 연결된 그래프 구조"
- "데이터 표현에서 다중의 비위계적 진입 및 출구 지점"을 허용
- 핵심 통찰: **위계적 분류체계는 더 큰 비위계적, 리좀적 지식 그래프 안에 존재할 수 있다** -- 위계는 전역적으로 비위계적인 구조 내의 국소적 현상이 된다

### 그래프 데이터베이스

그래프 데이터베이스(예: Neo4j, Apache AGE)는 구조적으로 리좀적 원리를 구현:
- 필수적인 루트 노드나 위계가 없음
- 어떤 노드든 엣지를 통해 다른 노드와 연결
- 어떤 지점에서든 탐색 시작 가능 (다중 진입/출구 지점)
- 관계가 일등 시민(first-class citizen)

### 시맨틱 웹 / 링크드 데이터

시맨틱 웹의 기반인 RDF (Resource Description Framework) 모델은 근본적으로 리좀적:
- 주어-술어-목적어 트리플이 어떤 개체든 연결 가능
- 중앙집중적 권위 불필요
- 팀 버너스리의 시맨틱 웹 비전은 탈중심화된, 비위계적 지식 접근과 일치

---

## 3. AI, LLM, 지식 그래프에서의 리좀적 사고

### AI 네트워크와 리좀

R.L. Bloom, "[Rooted in Nature: Why Rhizomes Are the Perfect Metaphor for AI Networks](https://medium.com/@hubspot.lo.ai/rooted-in-nature-why-rhizomes-are-the-perfect-metaphor-for-ai-networks-f5cd229c3dd1)" (Medium):
- AI 에이전트 네트워크는 고정된 시작/끝 지점이 없어 리좀 구조를 반영
- 리좀적 AI는 "전례 없는 적응성, 회복탄력성, 협력적 지능"을 보여줄 것
- 에이전트가 하향식 위계 없이 "간을 형성하는 생물학적 세포"처럼 자기 조직화
- 파괴 후 "재생산"과 재성장 가능 (비기표적 단절 원리)

### 트리 사고로부터의 탈출

Vishv Jeet, "[Breaking Free from Tree Thinking](https://medium.com/@vishv.jeet/breaking-free-from-tree-thinking-614ae93ede43)" (Medium):
- AI 추천 시스템은 "위계적 규칙을 넘어선 패턴 기반 연결"을 생성
- AI는 점점 더 "위계적 규칙 따르기보다 리좀적 패턴 인식"을 채용
- 인터넷, 블록체인, 오픈소스 커뮤니티가 리좀적 기술 구현 사례로 인용됨

### 다중 에이전트 LLM 스웜 인텔리전스 (2025-2026 연구)

최근 논문들이 기능적으로 리좀적인 아키텍처를 설명:

- **"Multi-Agent Systems Powered by Large Language Models: Applications in Swarm Intelligence"** (Frontiers in AI, 2025; [arXiv:2503.03800](https://arxiv.org/abs/2503.03800)) -- LLM이 다중 에이전트 환경에서 자기 조직화와 창발적 행동을 가능케 함
- **"Multi-Agent LLM Systems: From Emergent Collaboration to Structured Collective Intelligence"** ([Preprints.org, 2025](https://www.preprints.org/manuscript/202511.1370)) -- 다음 스케일링 프론티어는 더 큰 모델이 아닌 "모델들의 사회"로서의 구조화된 집단 지능
- **"Emergent Coordination in Multi-Agent Language Models"** ([arXiv:2510.05174](https://arxiv.org/abs/2510.05174)) -- 명시적 위계적 통제 없이 조정이 어떻게 창발하는지 연구
- **"Emergent Intelligence in Multi-Agent and LLM Systems: A Survey"** ([TechRxiv](https://www.techrxiv.org/users/992392/articles/1384935))

핵심 발견: "개발자가 엄격한 워크플로를 지정하지 않고 고수준 목표를 정의하여 에이전트들이 자연어로 소통하고 협력하게 하는" 상향식 조정은 정확히 AI 에이전트 설계에 적용된 리좀적 접근법이다.

주의: 순진한 "에이전트 스웜"은 "사고의 퇴화, 다수 따르기, 과잉 확신 합의" 등의 실패 모드에 취약하다.

---

## 4. Obsidian과 리좀적 지식 시스템

### Obsidian ([obsidian.md](https://obsidian.md/))

마크다운 기반의 "연결된 사고(linked thinking)" 지식 관리 앱:
- **양방향 링크** (`[[wikilinks]]`)로 자동 백링크 생성, 비선형적 발견 촉진
- **그래프 뷰**가 모든 노트를 노드와 엣지의 네트워크로 시각화 -- 위계를 부과하는 대신 "클러스터, 빈 공간, 고립된 노트"를 드러냄
- **태그**가 비배타적 분류 제공 (하나의 노트가 여러 카테고리에 동시 소속 -- 다양체 원리)
- **필수적 폴더 위계 없음** -- 링크와 태깅이 폴더를 대체하거나 보완 가능

Steven Thompson, "[Obsidian Graph View (searching nonhierarchical networks)](https://medium.com/a-voice-in-the-conversation/obsidian-graph-view-searching-nonhierarchical-networks-229630185e17)" (Medium) -- 그래프 뷰가 위계적 검색 대비 "실제 관계"를 드러낸다고 주장

### 제텔카스텐 방법 (Zettelkasten)

니클라스 루만의 제텔카스텐은 구조적으로 리좀적:
- 폴더 위치가 아닌 링크로 연결된 원자적 노트
- 강제된 읽기 순서나 위계 없음
- 시간이 지나면서 예상치 못한 연결의 창발
- 지식 네트워크로의 다중 진입점

Obsidian은 가장 인기 있는 디지털 제텔카스텐 구현체. 참고: [obsidian.rocks/getting-started-with-zettelkasten-in-obsidian/](https://obsidian.rocks/getting-started-with-zettelkasten-in-obsidian/)

### 한계

Obsidian 그래프 뷰는 규모에서 어려움 -- "수천 개의 노드와 엣지 렌더링은 한계에 도달" (출처: [wasi0013.com](https://wasi0013.com/2025/09/22/data-visualization-challenge-the-struggle-to-visualize-thousands-of-zettelkasten-notes-and-how-i-solved-it/))

---

## 5. 탈중심화된 AI 페르소나 / 에이전트 설계

### 에이전트 스웜 아키텍처

중앙 컨트롤러 없이 에이전트들이 P2P로 소통하고 동적으로 행동을 조정하는 구조. 리좀의 "접속과 이질성" 원리와 일치.

- [Galileo.ai: Architectures for Multi-Agent Systems](https://galileo.ai/blog/architectures-for-multi-agent-systems) -- 중앙집중 vs. 탈중심 조정 패턴 조사
- [Codefinity: Architecture of AI Agent Swarms](https://codefinity.com/blog/The-Architecture-Of-AI-Agent-Swarms) -- 공유 환경, 로컬 통신, 동적 역할 할당을 통한 스웜 설명

### AI 에이전트 페르소나

- **"How to Model AI Agents as Personas?"** ([arXiv:2603.03140](https://arxiv.org/abs/2603.03140)) -- "Persona Ecosystem Playground"를 적용하여 에이전트 행동 모델링, 41,300개 게시물 분석
- 동적 역할 할당으로 에이전트가 작업 진화에 따라 페르소나를 전환 -- 고정된 정체성 위계를 회피

### Gopedia 리좀 아키텍처 (한국 커뮤니티 논의)

CloudBro AI 커뮤니티([cloudbro.ai](https://www.cloudbro.ai/t/open-project-season-ii-backstage-gopedia/4059))에서 Backstage 환경 내 "Gopedia 리좀 아키텍처" 도입 논의. 기본 RAG를 넘어 지식 관계 추론과 통합 네트워크 구축을 목표. 실용적 권고는 RAG 시스템 내 GraphDB 구현, 메타데이터 품질(타임스탬프, 저자, 프로젝트, 키워드, 태그)을 핵심 인프라로 강조.

---

## 6. 요약

| 영역 | 리좀 적용 | 성숙도 |
|------|----------|--------|
| 지식 그래프 | 비위계적, 다중 진입점 데이터 구조 | 프로덕션 (Neo4j, Apache AGE) |
| 시맨틱 위키 | Adam Souzis의 Rhizome CMS (W3C, IEEE IS 게재) | 역사적/실험적 |
| 제텔카스텐/PKM | Obsidian, katnykiel/rhizome CLI + LLM 통합 | 활발, 널리 채택 |
| 다중 에이전트 AI | 스웜 인텔리전스, 위계 없는 창발적 조정 | 활발한 연구 (2025-2026) |
| AI 페르소나 | 고정된 정체성 위계 대신 동적 역할 전환 | 초기 연구 |
| 리좀적 학습 | 커뮤니티-커리큘럼, 창발 기반 교육학 | 확립된 이론 |

주목할 만한 격차: 리좀의 *구조적* 원리는 기술(그래프 DB, 링크 노트, 에이전트 스웜)에서 널리 구현되지만, 기술 프로젝트에서 들뢰즈와 가타리에 대한 명시적 철학적 참여는 드물다. katnykiel/rhizome 프로젝트는 합성된 지식 산출물을 들뢰즈의 용어를 따라 "plateaus"로 명명하고 LLM을 사용해 원자적 지식 단위 간 리좀적 연결을 생성한다는 점에서 주목할 만한 예외이다.

---

## 참고문헌

### 학술 자료
- Cabrera, D. "How do we structure knowledge? Enter the rhizome" -- [icenet.blog](https://icenet.blog/2014/12/02/how-do-we-structure-knowledge-enter-the-rhizome/)
- Gareth Hertz, "Rhizomatic Systems & The Emergence of Intelligence" -- [conceptlab.com](http://conceptlab.com/uci/mfa/hertz-rhizome-4.pdf)
- Dave Cormier, "Rhizomatic Learning" -- [davecormier.com](https://davecormier.com/edblog/2011/11/05/rhizomatic-learning-why-learn/)
- Alexios Brailas, "Designed to allow for Emergence: A Learning Rhizome" -- [researchcatalogue.net](https://www.researchcatalogue.net/view/782366/782367)
- [Rhizomatic learning - Wikipedia](https://en.wikipedia.org/wiki/Rhizomatic_learning)

### 한국어 자료
- [들뢰즈 리좀 사유에 대한 생태 철학적 해석 - DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE07294815)
- [천 개의 고원 1장 리좀 논의 - Daum Cafe](https://cafe.daum.net/milletune/REMJ/4)
- [Gopedia 리좀 아키텍처 - CloudBro AI Community](https://www.cloudbro.ai/t/open-project-season-ii-backstage-gopedia/4059)
