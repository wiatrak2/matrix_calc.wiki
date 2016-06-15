## rational

obiekty klasy rational reprezentują ułamki zwykłe o współczynnikach typu `int`

### konsturktory

```C++
    rational ( );
    rational ( int i );
    rational (int num, int denum);
```

w klasie rational występują trzy konstruktory. Konstruktor pusty tworzy ułamek 0/1. Konstruktor, który przyjmuje jako parametr `int i` tworzy ułamek i/1 natomiast konstruktor z dwoma parametrami `int num` oraz `int denum` tworzy ułamek postaci num/denum

### metody
```C++
    void normalize ( );
    static int gcd ( int n1, int n2 );
    rational abs (const rational& r);
```
metoda `normalize` oblicza gcd licznika i mianownika obiektu za pomocą funkcji `gcd` a następnie dzieli obie wartości ułamka przez ich największy wspólny dzielnik tworząc w ten sposób ułamek nieskracalny. Dodatkowo zapewnia, że `-` dla ułamka mniejszego od 0 zawsze jest w mianowniku. Metoda `rational abs` przyjmuje jako parametr obiekt klasy `rational` i zwraca jego wartość bezwzględną.

### operatory
```C++
    void operator += ( const rational& r );
    void operator += (int n);
    void operator -= ( const rational& r );
    void operator -= (int n);
    void operator *= ( const rational& r );
    
    struct cmp
    {
        bool operator ( ) ( const rational& r1, const rational & r2 ) const;
    };
    
    bool operator < (const rational& r) const;
    bool operator > (const rational& r) const;
    rational operator - ( const rational& r );
    rational operator + ( const rational& r1, const rational& r2 );
    rational operator - ( const rational& r1, const rational& r2 );
    rational operator * ( const rational& r1, const rational& r2 );
    rational operator / ( const rational& r1, const rational& r2 );
    bool operator == ( const rational& r1, int i);
    bool operator == ( const rational& r1, const rational& r2 );
    bool operator != ( const rational& r1, const rational& r2 );
    std::ostream& operator << ( std::ostream& stream, const rational& r );
```
klasa `rational` implementuje liczne operatory które nie tylko przydają się do wykonywania działań na ułamkach przez użytkownika, ale także są potrzebne do prawidłowego działania innych klas.