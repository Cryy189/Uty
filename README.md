import random
import time

class SpongeBobTD:
    def __init__(self):
        self.coins = 999999999
        self.gems = 999999999
        self.luck = 999999999  # UNLIMITED LUCK POINTS
        self.wave = 1
        self.towers = []  # list of your towers
        self.units = ["SpongeBob", "Patrick", "Squidward", "Sandy", "Mr. Krabs", "Plankton (evil tower)"]

    def roll_unit(self):
        # With unlimited luck → always get the BEST possible unit/trait
        rarity = "MYTHIC ★★★★★"
        unit = random.choice(self.units)
        trait = random.choice(["Surge (+25% SPA)", "Reach (+25% Range)", "Scholar (+50% XP)", "Crit Master", "Golden Krabby Patty"])
        print(f"\n🎉 CRATE OPENED! (Luck: INFINITE)")
        print(f"→ {rarity} {unit} with {trait} trait!")
        self.towers.append(f"{unit} ({trait})")
        return f"{unit} ({trait})"

    def fight_wave(self):
        print(f"\n🌊 WAVE {self.wave} - Jellyfish Invasion!")
        enemy_count = 8 + self.wave * 3
        print(f"{enemy_count} enemies incoming!")

        for i in range(enemy_count):
            dmg = random.randint(15, 35) + self.wave * 2
            print(f"Enemy {i+1} defeated by your towers! (+{dmg} coins)")
            self.coins += dmg
            time.sleep(0.2)

        reward = 200 + self.wave * 50
        self.coins += reward
        self.gems += 10 + self.wave // 3
        print(f"\nWAVE CLEARED! +{reward} coins & gems")
        self.wave += 1

        # Unlimited luck bonus every 5 waves
        if self.wave % 5 == 0:
            print("🍍 LUCKY BONUS! (infinite luck = free mythic roll)")
            self.roll_unit()

    def shop(self):
        print("\n🛒 KRUSTY KRAB SHOP (Unlimited money)")
        print("1. Buy Random Crate (free with infinite luck)")
        print("2. Upgrade All Towers")
        print("3. Open 10 Crates")
        choice = input("→ ")
        if choice == "1":
            self.roll_unit()
        elif choice == "2":
            print("All towers upgraded! Attack + Range boosted 🔥")
        elif choice == "3":
            print("Opening 10 crates with INFINITE LUCK...")
            for _ in range(10):
                self.roll_unit()
                time.sleep(0.3)

    def stats(self):
        print(f"\n=== SPONGEBOB TOWER DEFENSE ===")
        print(f"Wave: {self.wave} | Coins: {self.coins:,} | Gems: {self.gems:,}")
        print(f"Luck Points: INFINITE ✨")
        print(f"Your Towers ({len(self.towers)}):")
        for t in self.towers[-5:]:  # show last 5
            print(f"   • {t}")
        print("================================\n")

def main():
    print("🍍 SPONGEBOB TOWER DEFENSE - Unlimited Luck Edition 🍍")
    print("Built just for you - no bans, pure fun!")
    game = SpongeBobTD()

    while True:
        game.stats()
        print("What do you want to do?")
        print("1. Fight Next Wave")
        print("2. Open Crate (free mythic every time)")
        print("3. Shop / Buy Stuff")
        print("4. Quit")
        choice = input("→ ").strip()

        if choice == "1":
            game.fight_wave()
        elif choice == "2":
            game.roll_unit()
        elif choice == "3":
            game.shop()
        elif choice in ["4", "q"]:
            print("Thanks for playing! See you under the sea 🧽")
            break
        else:
            print("Invalid choice!")

if __name__ == "__main__":
    main()
