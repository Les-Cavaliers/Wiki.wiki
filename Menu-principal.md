# Script

## Attributs
```C#
[SerializeField] private TMP_Text TMP_Text_Username; // InputField coresspondant à l'username

private string Username {...} // string coresspondant à l'username
private bool IsUserNameValid {...} // revoie un bool correspondant à si l'username est valide ou non en fonction de certaines contitions
```

- Conditions pour qu’un Username soit valide:
    - non vide
    - longueur inferieur ou égale à 10