# C# and Unity Patterns

## Component access

```csharp
[SerializeField] private Rigidbody rb;

private void Awake()
{
    rb ??= GetComponent<Rigidbody>();
}
```

## Serializable configuration

```csharp
[CreateAssetMenu(menuName = "Game/Character Stats", fileName = "CharacterStats")]
public sealed class CharacterStats : ScriptableObject
{
    [Min(0f)] public float moveSpeed = 5f;
    [Min(0f)] public float jumpSpeed = 7f;
}
```

## Frame-independent movement

```csharp
private void FixedUpdate()
{
    Vector3 velocity = transform.TransformDirection(movementInput);
    velocity.y = rb.linearVelocity.y;
    rb.linearVelocity = Vector3.ClampMagnitude(velocity * moveSpeed, moveSpeed);
}
```

## Collision handling

```csharp
private void OnCollisionEnter(Collision collision)
{
    if (!collision.collider.CompareTag("Ground"))
        return;

    grounded = true;
}
```

## Event subscription

```csharp
private void OnEnable()
{
    healthChanged += HandleHealthChanged;
}

private void OnDisable()
{
    healthChanged -= HandleHealthChanged;
}
```
