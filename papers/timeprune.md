# TimePrune

- 한 줄 요약 (One-line takeaway): 오디오 토큰을 다 쓰지 않고, 변하는 부분만 남겨도 성능이 거의 유지된다.
- 연구 질문 (Research question): 긴 음성을 LLM에 넣을 때 계산을 어떻게 줄일 수 있는가.
- 핵심 아이디어 (Key idea): 표현이 변하는 곳에 정보가 있다. 비슷한 구간은 줄인다.
- 방법 (Method): 입력 오디오 토큰 → 변화량 계산 → 중요한 토큰만 선택 → LLM
- 결과 근거 (Evidence): 토큰 15% 유지, 원래 성능 98.4%, 계산 85.2% 감소
- 한계와 내 질문 (Limitations & questions): 변화 측정 수식은 아직 못 읽었다. 조용한 구간이 길면 어떻게 되는가.
- 용어 (Terms): token pruning = 토큰 가지치기, on-device AI = 온디바이스 AI
- 내 공부와의 연결 (Connection): [[온디바이스 AI]] 노트와 연결. 휴대폰에서 음성 인식을 돌리려면 이런 축소가 필요하다.
- 상태 (Status): 구조 파악
