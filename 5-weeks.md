# 2022.09.28 졸업프로젝트 회의보고서

## 개발환경 구축

개발언어로 Rust 선택후 설치 과정)

1. https://www.rust-lang.org/en-US/install.html 에서 프로그램 다운
2. $ rustup update - 최신버전 업데이트 
3. $ rustup self uninstall - 오류 수정 
4. $ rustc --version - 버전 확인
5. 빌드도구는 VScode 사용

## 라이브러리 선택
상의 결과 시뮬레이터를 만들때 이용할 라이브러리는 구글에서 무료 공개한 LiquidFun을 사용하기로 결정.

라이브러리에 익숙해지고자 2주의 적응 시간을 갖기로 결정.

## 라이브러리 예제 테스트

Rust로 포팅 된 [liquidfun-rust](https://github.com/rjanicek/liquidfun-rust) 라이브러리를 사용하였는데, 현재 개발이 중단되어서 오류가 발생하고 미구현된 부분이 있음. 그래서 해당 라이브러리를 Fork[(Repo)](https://github.com/TeamCafein/liquidfun-rust)해서 사용하기로 결정함. 

아래는 [공식 문서](https://google.github.io/liquidfun/Programmers-Guide/html/md__chapter02__hello__box2_d.html)의 예제를 Rust 버전으로 테스트해 본 것임.

```rust
pub fn createWorld() -> World {
    let mut world = World::new(&Vec2::new(0.0, -10.0));

    let mut ground_body_def = BodyDef::default();
    ground_body_def.position.set(0.0, -10.0);

    let ground_body = world.create_body(&ground_body_def);

    let mut ground_box = PolygonShape::new();
    ground_box.set_as_box(50.0, 10.0);

    ground_body.create_fixture(&FixtureDef::new(&ground_box));

    let mut body_def = BodyDef::default();
    body_def.body_type = BodyType::DynamicBody;
    body_def.position.set(0.0, 4.0);

    let body = world.create_body(&body_def);

    let mut dynamic_box = PolygonShape::new();
    dynamic_box.set_as_box(1.0, 1.0);

    let mut fixture_def = FixtureDef::new(&dynamic_box);
    fixture_def.density = 1.0;
    fixture_def.friction = 0.3;

    let time_step = 1.0 / 60.0;
    let velocity_iterations = 6;
    let position_iterations = 2;

    world
}
```
