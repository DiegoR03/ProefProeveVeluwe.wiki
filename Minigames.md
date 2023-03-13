# Minigames

We hebben twee minigames om de gebruiker te vermaken

### Aaien en Voeden
 er wordt van de camera een raycast getekend en als die contact maakt met een ```Collider``` die de ```Pettable```/```Food``` tag heeft. Als eerste kijken of er een finger op het scherm zit.

```cs
if (Input.touchCount <= 0)
{
    return;
}
```
^^^Check to see if there is a finger on the screen^^^

We kijken dan of de ```Raycast``` contact heeft gemaakt en of het contact heeft gemaakt met het ding waarmee we willen intracteren

```cs
_ray = _mainCamera.ScreenPointToRay(Input.touches[0].position);
if (!Physics.Raycast(_ray, out _hit) || _hit.collider == null || !_hit.collider.CompareTag("-Pettable/Food-")) return;
```
^^^Check to see if we hit our target^^^

### Aaien
Via de aai functie kan de speler het dier aaien. We plaatsen een hand op het contact punt met een ```Pettable``` tag en begginen we met het timen hoe lang het dier geaait wordt

```cs
HappinessBar.value += Time.deltaTime/PetTime;
        
var hitPosition = _hit.point;
PetHand.transform.position = new Vector3(hitPosition.x, hitPosition.y, PetHand.transform.position.z);

_isPetted = true;
PetHand.SetActive(true);
```
^^^Logic to execute when all checks return false^^^

### Voeren
Via de voer functie kan de speler voedsel slepen met de ```Food``` tag naar het dier om het te voeren. Hiermee verslepen we het voedsel en geven we het een nieuwe positie in de world space

```cs
var touch = Input.GetTouch(0);
var touchPosition = _camera.ScreenToWorldPoint(touch.position);
_hit.transform.position = new Vector3(touchPosition.x,touchPosition.y, _hit.transform.position.z);
```
^^^Logic to execute when all checks return false^^^

We kijken daarna of het dier deze voedsel wel kan op eten

```cs
private void OnTriggerStay(Collider other)
{
    if (other.gameObject != FoodNum[RequiredFoodNum].gameObject) return;
    HungerBar.value += Time.deltaTime/FeedTime;
}
```