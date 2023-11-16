# Interceptor
## 구현 내용  
1. 후원/봉사 게시물 열람 시 로그인 여부 확인
- Interceptor를 사용하여 후원 게시물 상세보기/ 봉사 게시물 상세보기 화면에 접속하기 전에 request검사를 하여 로그인이 되어있지 않다면(session정보가 없다면) 로그인 화면으로 자동으로 이동 시키는 기능을 구현하였다.
<br>

### 관련 이미지
<img src="https://github.com/Park-Seung-Kwon/Spring-Boot-Dasom/assets/112665201/ed3fc747-034a-45c5-8014-b618550494cf.gif" width="700">    
<br>

### 관련 코드   
<details close>
<summary>LoginInterceptor.java<a href="https://github.com/Park-Seung-Kwon/Spring-Boot-Dasom/blob/main/dasom/src/main/java/com/example/dasom/interceptor/LoginInterceptor.java">코드보기</a></summary>

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        HttpSession session = request.getSession();
        Object userNumber = session.getAttribute("userNumber");

        if(userNumber == null){
            response.sendRedirect("/user/login");
            return false;
        }
        return true;
    }
</details>

<details close>
<summary>InterceptorConfig.java<a href="https://github.com/Park-Seung-Kwon/Spring-Boot-Dasom/blob/main/dasom/src/main/java/com/example/dasom/config/InterceptorConfig.java">코드보기</a></summary>

    //로그인 여부 체크 인터셉터
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(loginInterceptor)
                //봉사활동 상세보기 진입단계
                .addPathPatterns("/cs/detail/**")
                //후원 결제페이지 진입단계
                .addPathPatterns("/donate/payPage/**")
                .order(1);
    }
</details>




