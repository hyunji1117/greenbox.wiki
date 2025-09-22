## API 설계 원칙
### Supabase Integration
- RESTful 패턴 준수
- 낙관적 업데이트 구현
- 에러 핸들링 표준화
```javascript
// API 호출 표준 패턴
const updateItem = async (id, data) => {
  try {
    // 낙관적 UI 업데이트
    setItems(optimisticUpdate);
    // 실제 API 호출
    const result = await supabase...
  } catch (error) {
    // 롤백 처리
  }
}