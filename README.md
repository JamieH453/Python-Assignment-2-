
teams=[]
players=[]
competitions=[]
team_comp=[]
 
def Rankings():
    print("-"*30)
    print("Rankings will be available at the end of the competition")

def create_team():
    global teams
   
def view_teams():
    if not teams:
        print("No teams have been added yet.")
    else:
        print("Current Teams:")
        for i, team in enumerate(teams, start=1):
            print(f"{i}. {team}")

def create_team():
    while True:
        print("-" * 30)
        print("1. Add teams")
        print("2. Remove a team")
        print("3. View teams")
        print("4. Return to main menu")

        choice = int(input("Your choice is: "))

        if choice == 1:
            teams.clear()
            for i in range(5):
                team = input(f"Please enter team {i + 1}: ")
                teams.append(team)
            print("Teams added successfully.")

      
        elif choice == 2:
            if not teams:
                print("No teams to remove.")
                continue

            view_teams()
            rem_choice = int(input("Which team number do you want to remove? "))

            if 1 <= rem_choice <= len(teams):
                removed = teams.pop(rem_choice - 1)
                print(f"{removed} removed.")

                new_team = input("Enter a new team to replace it: ")
                teams.append(new_team)
                print("Team replaced successfully.")
            else:
                print("Invalid choice.")

        elif choice == 3:
            view_teams()

    
        elif choice == 4:
            break

        else:
            print("Invalid option, try again.")

            create_team()
   
def settings():
  print("-"*30)
  print("welcome to settings")
 
def create_players():
    print("-"*30)
    print("Create players")
     
def create_competitions():
    while True:
        print("-" * 30)
        print("Create competitions")
        print("1. Team competition")
        print("2. Player competitions")
        print("3. Main menu")

        try:
          team_comp = int(input("Your choice? "))
        except ValueError:
            print("Please enter a number.")
            continue

        if team_comp == 3:
            return  

        elif team_comp == 2:
            print("Player competitions.")

        elif team_comp == 1:
            print("1. Add team competition")
            print("2. View team competitions")
            print("3. Return to main menu")
            try:
                comp_add = int(input("What would you like to do? "))
            except ValueError:
                print("Please enter a number.")
            if comp_add == 1:
                name = input("Enter competition name: ")
                competitions.append(name)
                print("Competition added successfully.")

            elif comp_add == 2:
                
                if not competitions:
                    print("No competitions have been added yet.")
                else:
                    print("Current Competitions:")
                    for i, comp in enumerate(competitions, start=1):
                        print(f"{i}. {comp}") 
            elif comp_add == 3:
                continue  

            else:
             print("Invalid option.")
            
            
            
   
             
                
def login():
    while True:
        try:
            passcode = int(input("What is your passcode (testing password is 1234): "))
            if passcode == 1234:
                Main_Menu()
            else:
                print("Incorrect password. Try again.")
                login()
        except ValueError:
                print("Please enter numbers only.")
                login()
 
def Welcome_Menu():
    print("-" * 30)
    print("Welcome to the system")
    print("1.View rankings (only available at the end of the competition)")
    print("2.Go to main menu (login needed)")
    try:
        choice = int(input("Which option would you like to choose: "))
        if choice == 1:
           Rankings()
        elif choice == 2:
            login()
        else:
            print("Invalid option.")
    except ValueError:
        print("Please enter a number.")
 
def Main_Menu():
    while True:
        print("-" * 30)
        print("Welcome to the main menu")
        print("1. Create competitions")
        print("2. Create teams")
        print("3. Create players")
        print("4. Settings")
        print("5. Exit")
 
        try:
            choice = int(input("Your choice is: "))
 
            if choice == 1:
                create_competitions()
            elif choice == 2:
                create_team()
            elif choice == 3:
                create_players()
            elif choice == 4:
                settings()
            elif choice == 5:
                print("Exiting the program.")
                break
            else:
                print("Invalid option")
 
        except ValueError:
            print("Please enter a number")
 
 
#program
Welcome_Menu()
 
 
        
