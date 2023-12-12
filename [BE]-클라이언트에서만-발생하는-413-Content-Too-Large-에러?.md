# 목차
1. [결론](#결론)
2. [이슈](#이슈)
3. [원인 파악](#원인-파악)
4. [트러블슈팅]()
5. [테스트]()
6. [소감]()

## 결론

⭐ _**Nginx 환경 파일에서 client_max_body_size로 허용하는 request body 크기를 설정하자!**_ ⭐

## 이슈

> 클라이언트에서만 발생하는 413 Content Too Large 에러

- 클라이언트 측에서 API를 붙인 후, 사진 업로드 테스트 시 413 에러가 계속 발생
- 그러나 Nest에서는 이미지 크기를 최대 10MB까지 허용하도록 설정
   ```typescript
   @UseInterceptors(FileInterceptor('image', { limits: { fileSize: 1024 * 1024 * 10 } })) 
   ```
- 게다가 로컬(localhost)로 테스트하면 이미지 업로드 정상 동작

## 원인 파악

### `가설1` NCP Object Storage에서의 파일 제한?

- postman으로 3MB 사진을 로컬로 전송해도 Nest에 잘 전달됨 _~~(console.log로 찍어봤다)~~_
- 그러면 Nest에서 Object Storage에 업로드할 때 문제가 발생하는가?
- Object Storage에서 파일 크기 제한에 대한 별도 설정 ❌

**NCP Object Storage API로 업로드할 때 디폴트 파일 크기 제한이 있는가?**

=> No! Object Storage에 약 3MB 이미지도 잘 업로드되었다.

![image](https://github.com/boostcampwm2023/iOS07-traveline/assets/62174395/6c9e6bb4-6520-44e6-9bc2-42b786ef15ec)

