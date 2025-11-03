# TASK DISRIBUTION AND SHI

<p>═══════════════════════════════════════════════════════════════════════
                         <p> GEOEXPERT PROJECT
                    <p> CODING TASK DISTRIBUTION 
                        <p> 4 TEAM MEMBERS 
<p>═══════════════════════════════════════════════════════════════════════

<p>PROJECT: GeoExpert - Web-Based Learning System
<p>COURSE: CT050-3-2-WAPP
<p>GITHUB: https://github.com/ezzojr/GeoExpert-
<p>
<p>
<p>═══════════════════════════════════════════════════════════════════════
<h2>                            GROUND RULES
<p>═══════════════════════════════════════════════════════════════════════

1. Each member works on DIFFERENT files to avoid conflicts
2. Everyone codes both frontend (.aspx) and backend (.cs)
3. Use Git branches for your features
4. Test your code before pushing
5. Add comments with your name in DBHelper.cs


<p>═══════════════════════════════════════════════════════════════════════
        <h2>            MEMBER A - AUTHENTICATION & HOME
<p>═══════════════════════════════════════════════════════════════════════

YOUR FILES:
□ Pages/Login.aspx + Login.aspx.cs
□ Pages/Register.aspx + Register.aspx.cs
□ Default.aspx + Default.aspx.cs
□ Site.Master + Site.Master.cs

YOUR TASKS:

1. LOGIN SYSTEM ENHANCEMENT
   □ Add "Remember Me" functionality using cookies
   □ Track failed login attempts (max 3, then lock for 5 minutes)
   □ Show proper error messages
   □ Redirect to correct page based on role (Admin → Dashboard, User → Profile)

2. REGISTRATION SYSTEM
   □ Check if username already exists (show error in real-time)
   □ Check if email already exists
   □ Password strength validation (at least 6 characters)
   □ Show success message after registration

3. HOMEPAGE (Default.aspx)
   □ Load featured countries from database (top 3 most viewed)
   □ Show real statistics (count users, countries, quizzes from database)
   □ Make all buttons and links functional
   □ Add "Latest Activity" section (optional)

4. SITE.MASTER (NAVIGATION)
   □ Show/hide navigation links based on login status
   □ Show username in navbar when logged in ("Welcome, John!")
   □ Make logout button work properly
   □ Fix all navigation links to correct pages

COMPLETION CHECKLIST:
✓ User can register successfully
✓ User can login with validation
✓ Failed login attempts are tracked
✓ Homepage shows real data from database
✓ Navigation changes for logged in/out users


<p>═══════════════════════════════════════════════════════════════════════
<h2>                    MEMBER B - COUNTRIES SYSTEM
<p>═══════════════════════════════════════════════════════════════════════

YOUR FILES:
□ Pages/Countries.aspx + Countries.aspx.cs
□ Pages/CountryDetail.aspx + CountryDetail.aspx.cs
□ App_Code/CountryHelper.cs (CREATE NEW FILE)

YOUR TASKS:

1. COUNTRIES LIST PAGE
   □ Implement region filter buttons (Asia, Europe, Americas, Africa, Oceania)
   □ Implement search functionality (search by country name or food)
   □ Add pagination (show 10 countries per page)
   □ Track country clicks (increment view count when user clicks)
   □ Add "Load More" button or page numbers

2. COUNTRY DETAIL PAGE
   □ Load full country information (name, flag, food, culture, fun fact)
   □ Embed YouTube video properly (if VideoURL exists)
   □ Show "Related Countries" section (3 countries from same region)
   □ Add breadcrumb navigation (Home > Countries > Japan)
   □ Track page views in database

3. DATABASE WORK
   □ Add Region column to Countries table:
     ALTER TABLE Countries ADD Region NVARCHAR(50);
   
   □ Add ViewCount column to Countries table:
     ALTER TABLE Countries ADD ViewCount INT DEFAULT 0;
   
   □ Update existing countries with regions:
     UPDATE Countries SET Region = 'Asia' WHERE Name IN ('Japan', 'China', 'India');
     UPDATE Countries SET Region = 'Europe' WHERE Name IN ('Italy', 'France', 'Spain');
     UPDATE Countries SET Region = 'Americas' WHERE Name IN ('USA', 'Mexico', 'Brazil');

4. CREATE COUNTRYHELPER.CS
   Create new file in App_Code folder with these methods:
   
   □ IncrementViewCount(int countryId)
     - Updates ViewCount in database when country is clicked
   
   □ GetCountriesByRegion(string region)
     - Returns all countries filtered by region
   
   □ GetRelatedCountries(string region, int currentCountryId)
     - Returns 3 random countries from same region (excluding current)
   
   □ GetTopViewedCountries(int count)
     - Returns most viewed countries for homepage

COMPLETION CHECKLIST:
✓ Search works (filters countries)
✓ Region filter works (shows only selected region)
✓ Country detail page loads all information
✓ Related countries appear at bottom
✓ View count increases when country is clicked


<p>═══════════════════════════════════════════════════════════════════════
<h2>                        MEMBER C - QUIZ SYSTEM
<p>═══════════════════════════════════════════════════════════════════════

YOUR FILES:
□ Pages/Quiz.aspx + Quiz.aspx.cs
□ Pages/QuizResult.aspx + QuizResult.aspx.cs (CREATE NEW PAGE)
□ App_Code/QuizHelper.cs (CREATE NEW FILE)

YOUR TASKS:

1. QUIZ TAKING PAGE (Quiz.aspx)
   □ Load quiz questions for selected country (get countryId from URL)
   □ Display questions with 4 options each (radio buttons)
   □ Show progress indicator (Question 3 of 10)
   □ Collect user's selected answers
   □ Add timer (OPTIONAL - 2 minutes per quiz)
   □ Prevent taking same quiz twice in 24 hours
   □ Save answers to session while taking quiz

2. CREATE QUIZ RESULT PAGE (QuizResult.aspx)
   Create new page to show results after quiz completion:
   
   □ Show final score (e.g., "You scored 8 out of 10!")
   □ Show percentage (e.g., "80% - Great job!")
   □ Show which questions were correct/wrong (green/red indicators)
   □ Show correct answers for wrong questions
   □ Show which badge was earned (if any)
   □ Add "Try Another Quiz" button
   □ Add "Back to Profile" button

3. QUIZ SCORING LOGIC
   □ Calculate score by comparing user answers with correct answers
   □ Save score to UserProgress table
   □ Call BadgeHelper.CheckAndAwardBadges() after saving score
   □ Track completion time (optional)

4. CREATE QUIZHELPER.CS
   Create new file in App_Code folder with these methods:
   
   □ CanTakeQuiz(int userId, int quizId)
     - Check UserProgress table for last attempt
     - If last attempt was < 24 hours ago, return false
     - Otherwise return true
   
   □ CalculateScore(Dictionary<int, int> userAnswers, int quizId)
     - Loop through user answers
     - Compare with correct answers from QuizOptions table
     - Return number of correct answers
   
   □ SaveQuizResult(int userId, int quizId, int score, int totalQuestions)
     - Insert into UserProgress table
     - Save userId, quizId, score, totalQuestions, and current date
   
   □ GetQuizQuestions(int countryId)
     - Get all quiz questions for a country with their options
     - Return as DataTable or List

5. COOLDOWN SYSTEM
   □ When user tries to take quiz, check last attempt date
   □ If less than 24 hours ago, show message: "You can retake this quiz in X hours"
   □ If more than 24 hours, allow quiz
   
   SQL to check:
   SELECT MAX(CompletedDate) FROM UserProgress 
   WHERE UserID = @UserID AND QuizID = @QuizID

COMPLETION CHECKLIST:
✓ Quiz loads questions correctly
✓ User can select answers
✓ Score calculates correctly
✓ Results page shows performance
✓ Can't retake same quiz within 24 hours
✓ Quiz result saves to database


═══════════════════════════════════════════════════════════════════════
                    MEMBER D - PROFILE & ADMIN SYSTEM
═══════════════════════════════════════════════════════════════════════

YOUR FILES:
□ Pages/Profile.aspx + Profile.aspx.cs
□ Admin/Dashboard.aspx + Dashboard.aspx.cs
□ Admin/ManageCountries.aspx + ManageCountries.aspx.cs
□ Admin/ManageQuizzes.aspx + ManageQuizzes.aspx.cs
□ Admin/ManageUsers.aspx + ManageUsers.aspx.cs
□ App_Code/BadgeHelper.cs (CREATE NEW FILE)

YOUR TASKS:

1. USER PROFILE PAGE (Profile.aspx)
   □ Load user information (username, email, join date)
   □ Show current streak with fire emoji 🔥
   □ Show all badges earned with dates and icons
   □ Show quiz history table (date, quiz name, score)
   □ Calculate statistics:
     - Total quizzes taken
     - Average score
     - Perfect scores count
   □ Update user streak on each login (call BadgeHelper.UpdateStreak)

2. ADMIN DASHBOARD (Admin/Dashboard.aspx)
   □ Check if user is Admin (if not, redirect to login)
   □ Show REAL statistics from database:
     - Total users: SELECT COUNT(*) FROM Users
     - Total countries: SELECT COUNT(*) FROM Countries
     - Total quizzes: SELECT COUNT(*) FROM Quizzes
     - Total badges awarded: SELECT COUNT(*) FROM Badges
   
   □ Show recent activity (last 10 quiz completions):
     - Username, Quiz name, Score, Date
   
   □ Show top 5 most viewed countries:
     - Country name, Flag emoji, View count
   
   □ Add quick action buttons linking to other admin pages

3. ADMIN - MANAGE COUNTRIES (ManageCountries.aspx)
   □ Style page to match blue gradient theme from Dashboard
   □ Implement COMPLETE CRUD:
     
     CREATE:
     - Form to add new country (Name, FlagImage, FoodName, FoodDescription, 
       CultureInfo, VideoURL, FunFact, Region)
     - Validate all required fields
     - Insert into database
     - Show success message
     
     READ:
     - Display all countries in GridView or table
     - Show: ID, Name, Food, Region, View Count
     - Sort by Name
     
     UPDATE:
     - Edit button for each country
     - Load data into form
     - Update database
     - Show success message
     
     DELETE:
     - Delete button for each country
     - Show confirmation dialog (JavaScript confirm)
     - Delete from database
     - Show success message

4. ADMIN - MANAGE QUIZZES (ManageQuizzes.aspx)
   □ Style page to match blue gradient theme
   □ Implement COMPLETE CRUD:
     
     CREATE:
     - Dropdown to select country
     - Textbox for question
     - 4 textboxes for options
     - Checkboxes to mark which option is correct
     - Insert quiz into Quizzes table
     - Insert 4 options into QuizOptions table
     - Show success message
     
     READ:
     - Display all quizzes grouped by country
     - Show: QuizID, Country Name, Question
     - Show option count for each quiz
     
     UPDATE:
     - Edit button for each quiz
     - Load question and options into form
     - Update in database
     
     DELETE:
     - Delete button for each quiz
     - Confirm before delete
     - Delete quiz (options will auto-delete due to CASCADE)

5. ADMIN - MANAGE USERS (ManageUsers.aspx)
   □ Style page to match blue gradient theme
   □ Display all users in table with columns:
     - UserID, Username, Email, Role, Streak, Join Date
   
   □ Add search functionality:
     - Search by username or email
     - Filter results in real-time
   
   □ Add "Change Role" button:
     - If User → change to Admin
     - If Admin → change to User
     - Update in database
     - Show confirmation
   
   □ Add "Delete" button:
     - Confirm before delete
     - Cannot delete yourself (current logged in admin)
     - Delete user from database
   
   □ Show user statistics (optional):
     - Number of quizzes taken
     - Number of badges earned

6. BADGE SYSTEM IMPLEMENTATION
   Badge Types to Award:
   
   🏆 Perfect Score (💯)
   - Award when: User scores 100% on any quiz
   - Check: if (score == totalQuestions)
   
   🔥 5-Day Streak
   - Award when: User logs in 5 days in a row
   - Check: if (userStreak >= 5)
   
   🔥🔥 7-Day Streak
   - Award when: User logs in 7 days in a row
   - Check: if (userStreak >= 7)
   
   📚 Quiz Master
   - Award when: User completes 10 quizzes
   - Check: SELECT COUNT(*) FROM UserProgress WHERE UserID = @UserID
   
   🌍 World Explorer
   - Award when: User views 20 different countries
   - Track country views separately (requires new table or logic)

7. CREATE BADGEHELPER.CS
   Create new file in App_Code folder with these methods:
   
   □ CheckAndAwardBadges(int userId, int score, int totalQuestions)
     Main method that checks all badge conditions:
     - Call CheckPerfectScoreBadge()
     - Call CheckQuizMasterBadge()
     - Call CheckStreakBadges()
     - Call CheckWorldExplorerBadge()
   
   □ CheckPerfectScoreBadge(int userId, int score, int totalQuestions)
     - If score == totalQuestions AND user doesn't have badge yet
     - Award "Perfect Score" badge
   
   □ CheckQuizMasterBadge(int userId)
     - Count quizzes completed by user
     - If count >= 10 AND user doesn't have badge yet
     - Award "Quiz Master" badge
   
   □ CheckStreakBadges(int userId)
     - Get user's current streak
     - If streak >= 5, award "5-Day Streak" badge
     - If streak >= 7, award "7-Day Streak" badge
   
   □ AwardBadge(int userId, string badgeName, string description)
     - Insert into Badges table
     - Only if badge doesn't already exist for this user
   
   □ HasBadge(int userId, string badgeName)
     - Check if user already has this badge
     - Return true/false
   
   □ UpdateStreak(int userId)
     - Get user's last login date
     - Get today's date
     - If last login was yesterday: increment streak
     - If last login was today: do nothing
     - If last login was more than 1 day ago: reset streak to 1
     - Update streak in Users table

8. STREAK TRACKING
   □ Call BadgeHelper.UpdateStreak(userId) on every login
   □ This should be in Login.aspx.cs after successful login
   □ Or in Site.Master.cs Page_Load if session exists
   
   Logic:
   1. Get last login date from database
   2. Compare with today
   3. If yesterday → CurrentStreak = CurrentStreak + 1
   4. If today → do nothing (already logged in today)
   5. If > 1 day ago → CurrentStreak = 1 (reset)
   6. Update LastLoginDate to today
   7. Check if new streak qualifies for badge

COMPLETION CHECKLIST:
✓ Profile page shows all user stats and badges
✓ Admin dashboard shows real database statistics
✓ Can add/edit/delete countries in admin panel
✓ Can add/edit/delete quizzes in admin panel
✓ Can view and manage users in admin panel
✓ Badges award automatically after quiz completion
✓ Streak updates correctly on each login
✓ Perfect Score badge awards when user gets 100%
✓ Quiz Master badge awards after 10 quizzes
✓ Streak badges award at 5 and 7 days


═══════════════════════════════════════════════════════════════════════
                    SHARED - DBHELPER.CS UPDATES
═══════════════════════════════════════════════════════════════════════

Everyone adds their methods to App_Code/DBHelper.cs

IMPORTANT: Add your name as a comment above your methods!

Example format:

// ==================== MEMBER A METHODS ====================

// Added by Member A - Nov 5, 2024
public static bool CheckUsernameExists(string username)
{
    string query = "SELECT COUNT(*) FROM Users WHERE Username = @Username";
    SqlParameter[] parameters = { 
        new SqlParameter("@Username", username) 
    };
    int count = Convert.ToInt32(ExecuteScalar(query, parameters));
    return count > 0;
}


// ==================== MEMBER B METHODS ====================

// Added by Member B - Nov 5, 2024
public static void IncrementViewCount(int countryId)
{
    string query = "UPDATE Countries SET ViewCount = ViewCount + 1 WHERE CountryID = @ID";
    SqlParameter[] parameters = { 
        new SqlParameter("@ID", countryId) 
    };
    ExecuteNonQuery(query, parameters);
}


// ==================== MEMBER C METHODS ====================

// Added by Member C - Nov 6, 2024
public static bool CanTakeQuiz(int userId, int quizId)
{
    string query = @"SELECT MAX(CompletedDate) FROM UserProgress 
                     WHERE UserID = @UserID AND QuizID = @QuizID";
    SqlParameter[] parameters = {
        new SqlParameter("@UserID", userId),
        new SqlParameter("@QuizID", quizId)
    };
    
    object result = ExecuteScalar(query, parameters);
    if (result == null || result == DBNull.Value)
        return true; // Never taken before
    
    DateTime lastAttempt = Convert.ToDateTime(result);
    TimeSpan diff = DateTime.Now - lastAttempt;
    return diff.TotalHours >= 24;
}


// ==================== MEMBER D METHODS ====================

// Added by Member D - Nov 6, 2024
public static int GetUserStreak(int userId)
{
    string query = "SELECT CurrentStreak FROM Users WHERE UserID = @UserID";
    SqlParameter[] parameters = { 
        new SqlParameter("@UserID", userId) 
    };
    return Convert.ToInt32(ExecuteScalar(query, parameters));
}


═══════════════════════════════════════════════════════════════════════
                        FILE OWNERSHIP TABLE
═══════════════════════════════════════════════════════════════════════

File/Folder                          Owner      Others Can Edit?
───────────────────────────────────────────────────────────────────────
Pages/Login.aspx + .cs               Member A   ❌ NO
Pages/Register.aspx + .cs            Member A   ❌ NO
Default.aspx + .cs                   Member A   ❌ NO
Site.Master + .cs                    Member A   ⚠️ Discuss First

Pages/Countries.aspx + .cs           Member B   ❌ NO
Pages/CountryDetail.aspx + .cs       Member B   ❌ NO
App_Code/CountryHelper.cs            Member B   ❌ NO

Pages/Quiz.aspx + .cs                Member C   ❌ NO
Pages/QuizResult.aspx + .cs          Member C   ❌ NO
App_Code/QuizHelper.cs               Member C   ❌ NO

Pages/Profile.aspx + .cs             Member D   ❌ NO
Admin/Dashboard.aspx + .cs           Member D   ❌ NO
Admin/ManageCountries.aspx + .cs     Member D   ❌ NO
Admin/ManageQuizzes.aspx + .cs       Member D   ❌ NO
Admin/ManageUsers.aspx + .cs         Member D   ❌ NO
App_Code/BadgeHelper.cs              Member D   ❌ NO

App_Code/DBHelper.cs                 Everyone   ✅ YES (add methods)
Styles/site.css                      Everyone   ✅ YES (coordinate)
Database scripts                     Everyone   ✅ YES (coordinate)


═══════════════════════════════════════════════════════════════════════
                            GIT WORKFLOW
═══════════════════════════════════════════════════════════════════════

STEP 1: Pull Latest Code
    git checkout main
    git pull origin main

STEP 2: Create Your Branch
    git checkout -b feature/member-a-login-system
    
    Branch naming:
    - Member A: feature/member-a-[feature-name]
    - Member B: feature/member-b-[feature-name]
    - Member C: feature/member-c-[feature-name]
    - Member D: feature/member-d-[feature-name]

STEP 3: Work on Your Code
    (Code, test, code, test...)

STEP 4: Commit Your Changes
    git add .
    git commit -m "Added login validation and session management"

STEP 5: Push Your Branch
    git push origin feature/member-a-login-system

STEP 6: Create Pull Request on GitHub
    - Go to GitHub repository
    - Click "Pull Requests"
    - Click "New Pull Request"
    - Select your branch
    - Add description of what you did
    - Request review from team member
    - Wait for approval and merge


═══════════════════════════════════════════════════════════════════════
                        COMMUNICATION GUIDELINES
═══════════════════════════════════════════════════════════════════════

DAILY CHECK-IN (5 minutes on WhatsApp/Discord):
□ What did you do yesterday?
□ What will you do today?
□ Any blockers or questions?

BEFORE PUSHING CODE:
□ Test your feature locally
□ Make sure it doesn't break existing features
□ Add meaningful commit messages
□ Check if you need to update DBHelper.cs

BEFORE MERGING:
□ Get at least 1 team member to review your code
□ Test on another computer if possible
□ Make sure no conflicts with main branch

IF YOU NEED HELP:
□ Ask in group chat first
□ Share screenshot of error
□ Share relevant code snippet
□ Don't stay stuck for more than 30 minutes!


═══════════════════════════════════════════════════════════════════════
                      TESTING CHECKLIST (Everyone)
═══════════════════════════════════════════════════════════════════════

Test your features before marking as complete:

MEMBER A:
□ Register new user successfully
□ Login with correct credentials works
□ Login with wrong credentials shows error
□ Failed login attempts tracked (try 3 times)
□ Homepage loads real data from database
□ Navigation links work for logged in/out users
□ Logout clears session and redirects

MEMBER B:
□ Countries list loads all countries
□ Search filters countries correctly
□ Region filter shows only selected region countries
□ Pagination works (next/prev buttons)
□ Country detail page loads all information
□ Related countries appear (3 from same region)
□ View count increases when country clicked

MEMBER C:
□ Quiz loads questions for selected country
□ Can select answers (radio buttons work)
□ Submit calculates score correctly
□ Results page shows performance
□ Cannot retake same quiz within 24 hours
□ Quiz result saves to database
□ Badge awarded if perfect score

MEMBER D:
□ Profile shows user information
□ Profile shows all badges earned
□ Profile shows quiz history
□ Streak updates on login
□ Admin can add new country
□ Admin can edit existing country
□ Admin can delete country
□ Admin can add new quiz with options
□ Admin can edit quiz
□ Admin can delete quiz
□ Admin can view all users
□ Admin can change user role
□ Admin can delete user
□ Badges award automatically after quiz
□ Streak badges award at correct days


═══════════════════════════════════════════════════════════════════════
                          DATABASE CHANGES LOG
═══════════════════════════════════════════════════════════════════════

Document any database changes here so everyone knows:

DATE         MEMBER    CHANGE
───────────────────────────────────────────────────────────────────────
Nov 5, 2024  Member B  Added Region column to Countries table
Nov 5, 2024  Member B  Added ViewCount column to Countries table
Nov 6, 2024  Member D  Added LastLoginDate column to Users table
Nov 6, 2024  Member C  Added Timer column to UserProgress (optional)

(Add more as you make changes)


═══════════════════════════════════════════════════════════════════════
                      CONTACT INFORMATION
═══════════════════════════════════════════════════════════════════════

Member A: [Name] - [Phone/Email]
Member B: [Name] - [Phone/Email]
Member C: [Name] - [Phone/Email]
Member D: [Name] - [Phone/Email]

GitHub Repository: https://github.com/ezzojr/GeoExpert-
Group Chat: [WhatsApp/Discord link]


═══════════════════════════════════════════════════════════════════════
                              GOOD LUCK!
═══════════════════════════════════════════════════════════════════════

Remember:
- Code your part well
- Test before pushing
- Help each other
- Communicate often
- Have fun building!

Let's make this project FIRE! 🔥


═══════════════════════════════════════════════════════════════════════
                            END OF DOCUMENT
═══════════════════════════════════════════════════════════════════════
