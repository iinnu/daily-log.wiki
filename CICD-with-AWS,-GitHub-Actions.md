# AWS S3 + cloudfront로 배포

cloudfront의 OAC 이용
- S3 버킷을 퍼블릭 설정, 웹 호스팅 설정 안해도 됨
- OAC 추가 후 S3 버킷에 적절한 정책 적용
  - ACCOUND_ID : 계정 ID, 프로필에서 복사
  - CLOUNDFRONT_DISTRIBUTION_ID : cloudfront 배포 아이디

참고 링크 : https://aws.amazon.com/ko/blogs/korea/amazon-cloudfront-introduces-origin-access-control-oac/

# GitHub Actions