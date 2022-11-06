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