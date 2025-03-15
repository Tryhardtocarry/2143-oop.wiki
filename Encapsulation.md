// Encapsulation is an OOP principle that restricts direct access to certain components of an object.
It is achieved by hiding data using private and exposing only the necessary parts through public methods.

class Player {
private:
    int health; // Private variable (cannot be accessed directly)
    int maxHealth;

public:
    // Constructor to initialize player health
    Player(int maxHP) {
        maxHealth = maxHP;
        health = maxHP; // Player starts with full health
    }

    // Public method to deal damage
    void takeDamage(int damage) {
        if (damage > 0) {
            health -= damage;
            if (health < 0) {
                health = 0; // Prevent negative health
            }
            cout << "Player took " << damage << " damage. Health: " << health << "/" << maxHealth << endl;
        } else {
            cout << "Invalid damage value!" << endl;
        }
    }

