## 📒 스토리북에서 스타일 별 스토리 컴포넌트를 다 만드는게 유용할까?

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/7b8a5fff-d02a-4039-83c1-f0f5417e80b4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-06-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.17.25.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220620%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220620T154159Z&X-Amz-Expires=86400&X-Amz-Signature=3ef48ecd83248ac5862eb58aea0c637dae189f95373c0347078c426d8cd527b3&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-06-15%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%252010.17.25.png%22&x-id=GetObject)

스토리 북을 이용해 위와 같이 버튼의 모든 스타일을 구현하던 중 모든 스토리 컴포넌트들을 다 만들어두는게 좋은지에 대한 의문이 들었다.


### ⁉️ 스토리 컴포넌트를 다 만든다는 건?

![스크린샷 2022-06-16 오전 11.47.19.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4231619f-b632-4af1-a4f9-bb0a6709a7a3/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-06-16_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.47.19.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220620%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220620T154215Z&X-Amz-Expires=86400&X-Amz-Signature=babf9174c6c1484d84b54b5d087e2aa405563556c1e690af9fac5d7df9afd137&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-06-16%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%252011.47.19.png%22&x-id=GetObject)

코드스쿼드에서 제공해준 Figma를 참고하여 프로젝트에 존재하는 모든 버튼 컴포넌트의 스타일들을 정의해두는 것! 위와같이 모든 경우의 컴포넌트를 다 만들어두고 속성값을 참고하는 용도로 사용하곤 했었다.

하지만 위와 같이 구현하다보니 작업 과정이 좀 번거로워 의문이 들었다!

스토리북의 Controls를 사용하여 Props에 따른 스타일들을 전부 확인이 가능한데 일부러 속성값들을 다 지정 한 컴포넌트들을 좌르륽 만들 필요가 있을까?

![스크린샷 2022-06-15 오후 10.18.11.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/14cefe4c-0dbe-4a98-a80b-8bb3ba2748ce/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-06-15_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.18.11.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220620%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220620T154237Z&X-Amz-Expires=86400&X-Amz-Signature=db696278e6737b83b1bf0cd3eea3d7c63d5ad2556a2f99a00dcc47a853af6147&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-06-15%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%252010.18.11.png%22&x-id=GetObject)

그렇지 않아도 이전 airbnb 미션에서 위와 같은 리뷰를 받은 적이 있다.


### 🤨 Dony’ Thinking

Storybook 자체가 Controls를 이용해 Props에 따른 스타일 변화를 확인 할 수 있는게 Storybook의 장점이라고 생각하는데 스타일 별로 모든 스토리 컴포넌트를 만드는게 장점을 살리지 못하는게 아닌가?!

이렇게 사용한다면 Html에 모든 컴포넌트를 나열해 만든 Template 페이지랑 다른 점이 몰까?!


## 🚥  Testing Tool 로서의 Storybook이라면?

Testing Tool 관점에서 보면 Props에 따라 컴포넌트가 어떻게 변경되는지를 체크하는 것이 주 목적이므로 모든 스토리 컴포넌트들을 작성하는건 오히려 비효율적일 수 있다.


## 🗂 Project Docs 로서의 Storybook이라면?

프로젝트의 문서화 툴이라는 관점에서 보면 Storybook은 해당 프로젝트에서 사용되는 모든 컴포넌트들을 기록하여 해당 컴포넌트들이 어떤 속성값을 가지고 있는지 확인 하는 것이 주 용도이므로 모든 스토리 컴포넌트들을 작성해야 유용한게 아닐까?

# Feedback
![스크린샷 2022-06-21 오전 12 44 15](https://user-images.githubusercontent.com/34249911/174638028-ebb5f09b-1350-4400-8f51-bd63dd988895.png)

