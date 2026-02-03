이 가이드는 `httpClient` 공통 모듈을 사용하여 각 HTTP 메서드별로 API를 정의하는 방법을 설명합니다. 모든 요청은 자동으로 **에러 핸들링**과 **Zod 스키마 검증**을 거칩니다.

### **1. GET (데이터 조회)**

데이터를 가져올 때는 응답받을 데이터의 스키마(`z.array` 또는 `z.object`)를 두 번째 인자로 전달합니다.

```tsx
// 예시: 게시글 목록 가져오기
export async function getPosts() {
  return Api.get(
    `/posts`,
    z.array(PostSchema) // 응답이 배열 형태일 때
  );
}

// 예시: 특정 공고의 자격 진단 결과 조회
export async function getEligibilityStatus(announcementId: number) {
  return Api.get(
    `/announcements/${announcementId}/status`,
    EligibilityResultSchema // 정의한 zod 타입
  );
}
```

### **2. POST (데이터 생성 및 작업 실행)**

세 번째 인자로 `body` 데이터를 보낼 수 있습니다.

```tsx
export async function postEligibilityDiagnosis(announcementId: number) {
  return Api.post(
    `/announcements/${announcementId}/eligibility/check`,
    EligibilityResultSchema // zod 스키마
    // 보낼 데이터가 없다면 body 생략 가능
  );
}

// 예시: 새로운 게시글 작성
export async function createPost(data: CreatePostDto) {
  // (요청 url, zod 스키마, 데이터)
  return Api.post(`/posts`, PostSchema, data);
}
```

### **3. PUT (데이터 전체 교체)**

기존 리소스의 전체 내용을 수정하거나 교체할 때 사용합니다.

```tsx
export async function updateAnnouncement(id: number, data: UpdateDto) {
  return Api.put(
    `/announcements/${id}`, 
    SuccessSchema, // zod 스키마
    data
  );
}
```

### **4. PATCH (데이터 일부 수정)**

리소스의 특정 필드만 업데이트할 때 사용합니다.

```tsx
export async function toggleAnnouncementStatus(id: number, isActive: boolean) {
  return Api.patch(
    `/announcements/${id}/status`,
    EligibilityResultSchema, // zod 스키마
    { isActive } // 일부 데이터만 전송
  );
}
```

### **5. DELETE (데이터 삭제)**

리소스를 삭제할 때 사용합니다. 보통 삭제 후 응답 바디가 비어있는 경우가 많으므로 `z.any()`를 주로 사용합니다.

```tsx
export async function deleteAnnouncement(id: number) {
  // 삭제 성공 시 보통 204 No Content가 반환되므로 z.any() 혹은 빈 객체용 스키마 사용
  return Api.delete(
    `/announcements/${id}`, 
    z.any()
  );
}
```