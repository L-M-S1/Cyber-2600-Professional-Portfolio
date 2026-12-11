# Create groups
New-LocalGroup -Name "M1-Readers"
New-LocalGroup -Name "M1-Operators"

# Prompt for password
$pw = Read-Host "Enter test account password" -AsSecureString

# Create users
New-LocalUser -Name "m1reader" -Password $pw
New-LocalUser -Name "m1operator" -Password $pw
New-LocalUser -Name "m1retired" -Password $pw

# Configure group membership
Add-LocalGroupMember -Group "M1-Readers" -Member "m1reader","m1operator"
Add-LocalGroupMember -Group "M1-Operators" -Member "m1operator"
Add-LocalGroupMember -Group "Users" -Member "m1reader","m1operator","m1retired"

# Disable retired account
Disable-LocalUser -Name "m1retired"

# Create course directories and test file
New-Item -ItemType Directory C:\CourseLab\Published
New-Item -ItemType Directory C:\CourseLab\Working
Set-Content C:\CourseLab\Published\notice.txt "Team notice"

# Configure published directory permissions
icacls C:\CourseLab\Published /inheritance:r /grant "Administrators:(OI)(CI)F" "SYSTEM:(OI)(CI)F" "M1-Readers:(OI)(CI)RX"

# Verify configuration
icacls C:\CourseLab\Published
icacls C:\CourseLab\Working
Get-LocalUser m1*
Get-LocalGroupMember M1-Readers
Get-LocalGroupMember M1-Operators
