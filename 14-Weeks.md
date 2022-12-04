# 레시피 체크

컵에 충돌체를 두고 안의 각각 입자 수를 프레임 마다 확인해서 어떤 순서로 얼마나 혼합했는지 체크.

<img width="468" alt="image" src="https://user-images.githubusercontent.com/12953393/205498155-d9a0a06d-e12b-47e1-8969-4ef973f74284.png">

```c#
[RequireComponent(typeof(ObiSolver))]
public class CupDetector : MonoBehaviour
{
    private ObiSolver solver;

    private void Awake()
    {
        solver = GetComponent<ObiSolver>();
    }

    private void OnEnable()
    {
        solver.OnCollision += OnCollision;
    }

    private void OnDisable()
    {
        solver.OnCollision -= OnCollision;
    }

    private void OnCollision(object sender, ObiSolver.ObiCollisionEventArgs e)
    {
        HashSet<int> currentParticles = new HashSet<int>();

        for (int i = 0; i < e.contacts.Count; ++i)
        {
            if (e.contacts.Data[i].distance < 0.001f)
            {

                Component collider;
                if (ObiCollider.idToCollider.TryGetValue(e.contacts.Data[i].other, out collider))
                {

                    if (collider == targetCollider)
                        currentParticles.Add(e.contacts.Data[i].particle);

                }
            }
        }

        particles.ExceptWith(currentParticles);
        counter += particles.Count;
        particles = currentParticles;
    }
}
```