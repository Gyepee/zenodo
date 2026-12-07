# The Architecture of Agentic Complexity
## AI 협업 공간을 위한 건축

*Not Giving AI Tasks, but Designing Spaces to Grow With It*  
*AI에게 일을 주는 것이 아닌, AI와 성장할 공간을 디자인하다*

개념 논문 초안 · 목표 분량 약 3쪽

### 초록

에이전트가 빠르게 작업할수록 산출물과 규약, 판단 기록도 빠르게 쌓인다. 후속 담당자가 이전 판단의 근거를 재구성하는 데 드는 시간이 늘어나면, 작업량 증가가 곧 협업의 성장으로 이어지지 않는다. 이 글은 프로젝트 공간에 판단을 남기고, 기능별 모듈의 경계를 실제 작업에 맞춰 바꾸는 협업 구조를 제안한다. 성장의 기준은 협업이 거듭될수록 다음 참여자가 필요한 맥락을 더 쉽게 찾아 작업을 이어갈 수 있는가이다.

### 1. 서론 — 압축된 시간축

AI 에이전트는 한 세션 동안 여러 작업을 수행할 수 있다. 다음 세션에 어떤 목적과 판단 근거가 주어질지는 협업 시스템의 설계에 달려 있다. 메모리와 요약은 핵심 내용을 전달하지만 결정 당시의 근거나 검토한 대안을 생략할 수 있다. gIBIS는 쟁점, 대안이 되는 입장, 찬반 논거를 연결해 설계 논의를 기록했다(Conklin & Begeman, 1988). 이 글은 그 연결을 자료의 판과 판단의 적용 범위까지 확장해 후속 담당자에게 넘기는 방식을 제안한다.

283회의 개발 세션을 기록한 단일 프로젝트에서, 에이전트용 문맥 인프라는 약 100줄의 작업 규약으로 시작해 약 2만 6천 줄로 늘었고 유지에 주 평균 1~2시간이 들었다(Vasilopoulos, 2026). 소프트웨어 개발 에이전트를 만드는 실무자 연구에서도 코드 생산을 사람의 이해와 검토가 따라가지 못하는 ‘이해 부채’가 보고됐다(Lyu 외, 2026).

인간 사회가 수십만 년에 걸쳐 협업과 지식을 축적하며 다뤄 온 문제의 일부가 AI 협업 공간에서는 몇 년 사이 나타난다. 역할은 늘고 결정은 겹치며 새 참여자가 읽어야 할 기록이 불어난다. 이 압축된 시간축에서 묻는다. 작업량이 늘어날 때, 한 사람이 모든 기록을 읽지 않고도 중요한 판단의 근거를 찾아 다음 담당자에게 넘길 수 있는가?

### 2. 기능의 경계와 점진적 성장

Simon(1962)은 칸막이로 나눈 건물에서 한 방 안의 온도가 먼저 고르게 되고 방 사이의 온도 차이는 더 천천히 줄어드는 예로 근사 분해 가능성을 설명했다. 협업 공간에서도 기능 안에서 처리할 일과 경계를 넘어 조정할 일을 구분할 수 있다. Parnas(1972)의 색인 프로그램 사례는 변경 가능성이 있는 결정을 한 모듈에 두면 다른 모듈이 그 내부 방식을 몰라도 작업을 이어갈 수 있음을 보여준다. 오리건 대학 캠퍼스 계획의 점진적 성장과 진단은 작은 변경을 거듭하며 전체를 조정하는 건축적 유비를 제공한다(Alexander 외, 1975).

### 3. 협업 공간의 설계와 인계

각 모듈에는 목적, 책임, 완료 조건, 주요 판단과 산출물의 위치를 둔다. 상위 공간에는 프로젝트의 목적과 공통 규칙, 사람이 맡을 판단, 모듈 간 충돌을 조정할 곳을 명시한다. 같은 책임의 작업인지, 판단 근거를 한곳에서 찾을 수 있는지, 다른 모듈에 어떤 정보를 넘겨야 하는지에 따라 경계를 조정한다. 서로 다른 책임의 작업이 반복되고 사람이나 에이전트가 근거를 찾느라 관련 없는 기록까지 읽어야 하면 나눈다. 같은 판단을 중복 관리하거나 매번 두 모듈을 함께 읽어야 하면 합치는 방안을 검토한다. 완료 조건을 충족한 모듈은 남은 책임을 인계하고 검색 가능한 기록을 남긴 뒤 닫는다.

예를 들어 자료 수집과 원고 검토를 나눈 뒤, 검토 담당자가 자료 2판을 보고 제3절의 특정 주장에 해당 출처를 쓰지 않기로 했다고 하자. 기록에는 판단한 사람, 자료 판, 적용 대상, 제외 근거, 다음 담당자가 다시 확인할 조건을 남긴다. 주장이나 자료가 바뀌면 새 조합으로 판단한다. 실제 코드 프로젝트에서도 오래된 명세가 에이전트를 폐기된 코드 경로로 이끌었고, 테스트에서 드러난 오류의 원인을 사람이 진단해야 했다(Vasilopoulos, 2026, 5.2절). 작업 진행 상태와 사람에게 결정을 요청하는 상태도 따로 표시한다. 검토 요청은 결정할 질문과 근거, 적용 범위를 함께 보여준다.

### 4. 프로젝트 공간이 기억한다

모델을 에이전트가 타고난 지능에 비유한다면 작업 문맥은 일터에서 익히는 문화에 가깝다. Hutchins(1995)의 조종실에서 속도 정보는 조종사와 계기, 절차를 통해 유지된다. Smallville에서는 파티 정보가 대화로 퍼졌고 연구진은 각 에이전트의 기억 기록에서 그 근거를 추적했다(Park 외, 2023). 이 글의 설계는 프로젝트 공간에 판단과 근거를 남겨, 담당자가 교체되어도 같은 기록에서 출발할 수 있게 한다.

후속 작업에서는 공개 데이터로 동일한 인계 과제를 수행하며 전체 이력과 모듈 인계 기록을 비교한다. 긴 입력에서 같은 근거의 위치에 따라 모델 성능이 달라질 수 있다는 실험 결과는 이 비교를 수행할 이유를 제공한다(Liu 외, 2024). 평가는 올바른 자료 판과 판단 범위를 찾았는지, 얼마나 걸렸는지, 사람이 추가 근거를 얼마나 자주 요청했는지를 살핀다.

### 참고문헌

- Alexander, C., Silverstein, M., Angel, S., Ishikawa, S., & Abrams, D. (1975). The Oregon Experiment. Oxford University Press.
- Conklin, J., & Begeman, M. L. (1988). gIBIS: A Hypertext Tool for Exploratory Policy Discussion. ACM Transactions on Office Information Systems, 6(4), 303–331. https://doi.org/10.1145/58566.59297
- Hutchins, E. (1995). How a Cockpit Remembers Its Speeds. Cognitive Science, 19(3), 265–288. https://doi.org/10.1207/s15516709cog1903_1
- Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., & Liang, P. (2024). Lost in the Middle: How Language Models Use Long Contexts. Transactions of the Association for Computational Linguistics, 12, 157–173. https://doi.org/10.1162/tacl_a_00638
- Lyu, Y., Williams, D., Shi, J., Sun, Z., Peng, C., Yang, Z., Sarro, F., & Lo, D. (2026). How Do Practitioners Build SE Agents? Insights from a Mixed-Methods Study. arXiv:2607.10856. https://arxiv.org/abs/2607.10856
- Park, J. S., O'Brien, J. C., Cai, C. J., Morris, M. R., Liang, P., & Bernstein, M. S. (2023). Generative Agents: Interactive Simulacra of Human Behavior. UIST '23. https://doi.org/10.1145/3586183.3606763
- Parnas, D. L. (1972). On the Criteria To Be Used in Decomposing Systems into Modules. Communications of the ACM, 15(12), 1053–1058. https://doi.org/10.1145/361598.361623
- Simon, H. A. (1962). The Architecture of Complexity. Proceedings of the American Philosophical Society, 106(6), 467–482. https://www.jstor.org/stable/985254
- Vasilopoulos, A. (2026). Codified Context: Infrastructure for AI Agents in a Complex Codebase. arXiv:2602.20478v1. https://arxiv.org/abs/2602.20478v1
