```
📂 src
 └── 📂 main         
      ├── 📂 java          			
      |     └── 📂 com           		
      |          └── 📂 tellme        	
      |               └── 📂 tellme
      |                    ├── 📂 commons  	
      |                    |    ├── 📂 auth
      |                    |    ├── 📂 config
      |                    |    ├── 📂 constant
      |                    |    ├── 📂 enums
      |                    |    ├── 📂 exception 
      |                    |    ├── 📂 response
      |                    ├── 📂 domain # 도메인 별로 패키지 분리
      |                    |    ├── 📂 auth
      |                    |    ├── 📂 survey
      |                    |    └── 📂 user
      |                    |         ├── 📂 application # Service
      |                    |         ├── 📂 entitiy # Entity
      |                    |         ├── 📂 persistence # Repository
      |                    |         └── 📂 presentation # Controller, DTO
      ├                    └── 📄 WordiApplication.java
      └── 📂 resources
           └── 📄 applicaiton.yml


```