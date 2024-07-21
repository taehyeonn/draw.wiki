# 브랜치 전략
![스크린샷 2024-07-21 오후 3 15 00](https://github.com/user-attachments/assets/de1327b9-9af6-4fea-8717-4243672a6254)

초기 단계(정식 릴리즈 이전)에서는 개발의 효율성을 위해 feature -> main으로 바로 merge한다.


![스크린샷 2024-07-21 오후 3 16 31](https://github.com/user-attachments/assets/65a89c7b-59fd-49a9-a681-c7a8ef573db7)

정식 릴리즈 이후부터는 중간 브랜치인 develop을 두고 feature -> develop -> main 순으로 merge한다.


|브랜치|역할|규칙|
|:-:|:-:|:-:|
|main|배포 가능한 브랜치|즉시 배포 가능한 코드만을 가진다.|  
|develop|통합하는 브랜치|개발이 끝난 기능을 통합한다.|  
|feature|모든 작업 브랜치|develop 브랜치에서 checkout하여 기능개발, 수정, 리팩토링 등 작업 후 develop 브랜치에 merge 후 삭제한다. |  