1. mvn clean package 명령어로 프로젝트를 빌드한다.
2. 빌드후 생성된 docs html파일을 찾는다.
    
    
<img width="443" height="95" alt="image" src="https://github.com/user-attachments/assets/6d22e653-8b96-4501-b304-fef354fdb4f4" />

    
    - target/generated-docs안에 생성된다.
3. 소스 코드를 전체 복사후에 front service 리소스 폴더안에 html 파일을 만들어 붙여넣기 한다
    
<img width="223" height="246" alt="image" src="https://github.com/user-attachments/assets/68128e64-b5be-492a-8f37-1a0faaa3c897" />

    
    - 이름은 각서비스이름으로 생성후에 붙여넣으면 된다.
4. api-docs.html 의 링크를 수정한다.
    
<img width="545" height="344" alt="image" src="https://github.com/user-attachments/assets/6026b539-bb1d-4f0d-a6c9-b705df801de8" />

    
    - 각 서비스의 링크를 수정하여 붙여 넣는다.
5. WebConfig 파일을 수정하여 컨트롤러를 붙인다.
    
<img width="943" height="94" alt="image" src="https://github.com/user-attachments/assets/7b2c1bc8-e3d7-420d-8594-e1be0b0a4f5a" />

    
6. 잘들어가지는지 확인하고 디벨롭에 푸쉬한다. (api-docs로 들어가는 첫경로는 페이지 푸터에 붙어있다.)