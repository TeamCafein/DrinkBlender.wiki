# 10주차

## 입자 색상 처리

확산 데이터에 RGB값을 넣고 이를 이용해서 색을 결정 함.

- Coffee

  <img width="360" alt="image" src="https://user-images.githubusercontent.com/12953393/200177992-921e46d3-1ef0-45be-ac90-1031ec8ae238.png">

- Milk

  <img width="354" alt="image" src="https://user-images.githubusercontent.com/12953393/200178020-870685fc-a497-4f14-bf19-d56924150d05.png">


```cs
void LateUpdate()
{
    for (int i = 0; i < emitter.solverIndices.Length; ++i)
    {
        int k = emitter.solverIndices[i];
        emitter.solver.colors[k] = new Color(emitter.solver.userData[k][0], emitter.solver.userData[k][1], emitter.solver.userData[k][2], emitter.solver.userData[k][3]);
    }
}
```

## 입력 처리

<img width="670" alt="image" src="https://user-images.githubusercontent.com/12953393/200178666-3d2d6c01-d57e-46df-9d71-0847538a783b.png">

[Video](https://youtu.be/jfraAwQpbzI)

마우스 좌클릭 시 커피가 나오고, 마우스 우클릭 시 우유가 나옴.

마우스 위치에서 나오도록 해야하지만 그럴 경우 렌더링이 되지 않는 문제가 있어 주석 처리 함.

```cs
public class Controller : MonoBehaviour
{
    public ObiEmitter coffee;
    public ObiEmitter milk;

    void Update()
    {
        var point = Camera.main.ScreenToWorldPoint(Input.mousePosition);

        //this.coffee.transform.position = point;
        //this.milk.transform.position = point;

        if (Input.GetMouseButtonDown(0))
        {
            coffee.speed = 1;
        }

        if (Input.GetMouseButtonUp(0))
        {
            coffee.speed = 0;
        }

        if (Input.GetMouseButtonDown(1))
        {
            milk.speed = 1;
        }

        if (Input.GetMouseButtonUp(1))
        {
            milk.speed = 0;
        }
    }
}
```

## 다음 목표

 - [ ] 렌더링 문제 해결
 - [ ] 드래그 가능한 우유곽, 커피 추출기 제작