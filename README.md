teams = []
players = []
competitions = []
team_scores = {}
player_groups = []
player_competition_results = {}

def leaderboard():  
    print("_" * 40)
    print("TOURNAMENT LEADERBOARD")
    print("_" * 40)
    
    if not competitions:
        print("No competitions created yet.")
        return

    if team_scores:
        print("\nTEAM STANDINGS:")
        sorted_teams = sorted(team_scores.items(), key=lambda x: x[1], reverse=True)
        for rank, (team, score) in enumerate(sorted_teams, 1):
            print(f"{rank}. {team}: {score} points")
    
    if player_competition_results:
        print("\nPLAYER COMPETITION RESULTS:")
        for comp_name, results in player_competition_results.items():
            print(f"\n{comp_name}:")
            for rank, (player, score) in enumerate(results, 1):
                print(f"  {rank}. {player}: {score} points")
    
    print("_" * 40)

def assign_players_to_competitions():
    player_groups.clear()
    for i in range(0, len(players), 5):
        player_groups.append(players[i:i + 5])

def get_valid_input(prompt, valid_options=None, input_type=str):
    while True:
        try:
            if input_type == int:
                user_input = int(input(prompt))
            else:
                user_input = input(prompt).strip().upper()
            
            if valid_options and user_input not in valid_options:
                print(f"Please enter one of: {valid_options}")
                continue
            return user_input
        except ValueError:
            print("Please enter a valid value.")

def enter_scores():
    print("-" * 30)
    print("Enter scores for all competitions")

    if not teams:
        print("Please create teams first!")
        return

    if not competitions or len(competitions) < 5:
        print("Please create 1 team competition and 4 player competitions first!")
        return

    if not players or len(players) != 20:
        print("Please create exactly 20 players first!")
        return

    assign_players_to_competitions()

    if len(player_groups) != 4:
        print("Player grouping failed. Make sure you have exactly 20 players.")
        return

    team_scores.clear()
    player_competition_results.clear()
    
    for team in teams:
        team_scores[team] = 0

    team_comps = competitions[:1]
    player_comps = competitions[1:5]

    for comp_num, comp in enumerate(team_comps, start=1):
        print("=" * 30)
        print(f"Team Competition {comp_num}: {comp}")
        print("=" * 30)

        for game in range(5):
            print(f"Game {game + 1}")

            for i in range(0, len(teams), 2):
                t1 = teams[i]
                t2 = teams[i+1]

                result = get_valid_input(f"{t1} vs {t2} (W/L/D for {t1}): ", ["W", "L", "D"], str)

                if result == "W":
                    team_scores[t1] += 30
                    team_scores[t2] += 5
                elif result == "L":
                    team_scores[t2] += 30
                    team_scores[t1] += 5
                else:
                    team_scores[t1] += 10
                    team_scores[t2] += 10

            print("\nCurrent Standings:")
            sorted_teams = sorted(team_scores.items(), key=lambda x: x[1], reverse=True)
            for rank, (team, score) in enumerate(sorted_teams, start=1):
                print(f"{rank}. {team}: {score} points")
            print()

    for comp_num, comp in enumerate(player_comps, start=1):
        print("=" * 30)
        print(f"Player Competition {comp_num}: {comp}")
        print(f"Players: {player_groups[comp_num - 1]}")
        print("=" * 30)

        player_scores = {player: 0 for player in player_groups[comp_num - 1]}
        
        for game in range(5):
            print(f"Game {game + 1}")
            for player in player_groups[comp_num - 1]:
                score = get_valid_input(f"Enter score for {player}: ", None, int)
                player_scores[player] += score
            
            print("\nCurrent Player Standings:")
            sorted_players = sorted(player_scores.items(), key=lambda x: x[1], reverse=True)
            for rank, (player, score) in enumerate(sorted_players, start=1):
                print(f"{rank}. {player}: {score} points")
            print()
        
        player_competition_results[comp] = sorted(player_scores.items(), key=lambda x: x[1], reverse=True)

    print("=" * 30)
    print("FINAL TOURNAMENT RESULTS")
    print("=" * 30)

    print("\nTEAM TOURNAMENT FINAL STANDINGS:")
    sorted_teams = sorted(team_scores.items(), key=lambda x: x[1], reverse=True)
    for rank, (team, score) in enumerate(sorted_teams, start=1):
        print(f"{rank}. {team}: {score} points")

def Rankings():
    print("-" * 30)
    if team_scores or player_competition_results:
        leaderboard()
    else:
        print("No competition results available yet.")
        print("Please run competitions first to see rankings.")

def view_teams():
    if not teams:
        print("No teams have been added yet.")
    else:
        print("Current Teams:")
        for i, team in enumerate(teams, start=1):
            print(f"{i}. {team}")

def create():
    while True:
        print("-" * 30)
        print("Team Management")
        print("1. Add teams")
        print("2. Remove a team")
        print("3. View teams")
        print("4. Return to main menu")

        choice = get_valid_input("Your choice is: ", ["1", "2", "3", "4"], str)

        if choice == "1":
            teams.clear()
            print("Enter 4 teams:")
            for i in range(4):
                team = input(f"Please enter team {i + 1}: ").strip()
                while not team or team in teams:
                    team = input("Team name must be unique and not empty: ").strip()
                teams.append(team)
            print("Teams added successfully.")

        elif choice == "2":
            if not teams:
                print("No teams to remove.")
                continue

            view_teams()
            rem_choice = get_valid_input("Which team number do you want to remove? ", None, int)
            if rem_choice < 1 or rem_choice > len(teams):
                print("Invalid team number.")
                continue

            removed_team = teams.pop(rem_choice - 1)
            new_team = input(f"Enter a new team to replace '{removed_team}': ").strip()
            while not new_team or new_team in teams:
                new_team = input("Team name must be unique and not empty: ").strip()
            teams.append(new_team)
            print("Team replaced successfully.")

        elif choice == "3":
            view_teams()

        elif choice == "4":
            break

def settings():
    print("-" * 30)
    print("Settings Menu")
    print("1. Reset all data")
    print("2. View system info")
    print("3. Return to main menu")
    
    choice = get_valid_input("Your choice is: ", ["1", "2", "3"], str)
    
    if choice == "1":
        confirm = input("Are you sure you want to reset all data? (yes/no): ").lower()
        if confirm == 'yes':
            teams.clear()
            players.clear()
            competitions.clear()
            team_scores.clear()
            player_groups.clear()
            player_competition_results.clear()
            print("All data has been reset.")
        else:
            print("Reset cancelled.")
    elif choice == "2":
        print(f"Teams: {len(teams)}")
        print(f"Players: {len(players)}")
        print(f"Competitions: {len(competitions)}")
        print(f"Competitions completed: {'Yes' if team_scores or player_competition_results else 'No'}")

def create_players():
    while True:
        print("-" * 30)
        print("Player Management")
        print("1. Create players")
        print("2. View players")
        print("3. Return to main menu")

        choice = get_valid_input("Your choice is: ", ["1", "2", "3"], str)

        if choice == "1":
            players.clear()
            print("Enter 20 players:")
            for i in range(20):
                player = input(f"Please enter player {i + 1}: ").strip()
                while not player or player in players:
                    player = input("Player name must be unique and not empty: ").strip()
                players.append(player)
            print("Players added successfully.")

        elif choice == "2":
            view_players()

        elif choice == "3":
            break

def view_players():    
    if not players:
        print("No players have been added yet.")
    else:
        print("Current players:")
        for i, player in enumerate(players, start=1):
            print(f"{i}. {player}")

def create_competitions():
    while True:
        print("-" * 30)
        print("Create competitions")
        print("1. Team competition")
        print("2. Player competitions")
        print("3. View current competitions")
        print("4. Return to main menu")

        comp = get_valid_input("Your choice is: ", ["1", "2", "3", "4"], str)

        if comp == "4":
            return

        elif comp == "1":
            competitions.clear()
            comp_name = input("Enter team competition name: ").strip()
            while not comp_name:
                comp_name = input("Competition name cannot be empty. Please enter name: ").strip()
            competitions.append(comp_name)
            print("Team competition added successfully.")

        elif comp == "2":
            if len(competitions) < 1:
                print("Please create the team competition first.")
                continue
                
            competitions[:] = competitions[:1]
            
            print("Enter 4 player competitions:")
            for i in range(4):
                comp_name = input(f"Enter player competition {i + 1}: ").strip()
                while not comp_name:
                    comp_name = input("Competition name cannot be empty. Please enter name: ").strip()
                competitions.append(comp_name)
            print("Player competitions added successfully.")

        elif comp == "3":
            if not competitions:
                print("No competitions created yet.")
            else:
                print("Current competitions:")
                print(f"Team Competition: {competitions[0]}")
                if len(competitions) > 1:
                    print("Player Competitions:")
                    for i, comp in enumerate(competitions[1:], 1):
                        print(f"  {i}. {comp}")

def login():
    max_attempts = 3
    attempts = 0
    
    while attempts < max_attempts:
        passcode = input("What is your passcode: ").strip()
        if passcode == "1234":
            print("Login successful!")
            Main_Menu()
            return
        else:
            attempts += 1
            remaining = max_attempts - attempts
            if remaining > 0:
                print(f"Incorrect password. {remaining} attempts remaining.")
            else:
                print("Too many failed attempts. Access denied.")

def Welcome_Menu():
    print("-" * 30)
    print("Welcome to the Tournament Management System")
    print("1. View rankings")
    print("2. Go to main menu")

    choice = get_valid_input("Which option would you like to choose: ", ["1", "2"], str)
    
    if choice == "1":
        Rankings()
        Welcome_Menu()  
    elif choice == "2":
        login()

def Main_Menu():
    while True:
        print("-" * 30)
        print("MAIN MENU")
        print("1. Create competitions")
        print("2. Create teams")
        print("3. Create players")
        print("4. Settings")
        print("5. Enter scores")
        print("6. View leaderboard")
        print("7. Exit")
        print("8. Return to welcome menu")

        choice = get_valid_input("Your choice is: ", [str(i) for i in range(1, 9)], str)

        if choice == "1":
            create_competitions()
        elif choice == "2":
            create()
        elif choice == "3":
            create_players()
        elif choice == "4":
            settings()
        elif choice == "5":
            enter_scores()
        elif choice == "6":
            leaderboard()
        elif choice == "7":
            print("Thank you for using the Tournament Management System!")
            break
        elif choice == "8":
            Welcome_Menu()
            break

if __name__ == "__main__":
    Welcome_Menu()
        
