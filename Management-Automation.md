# Option 3
Search the internet for a script created by another community member. In your own words, explain line by line what the script is doing and then get it running in your environment.  

# My found script
https://github.com/tbender4/Easy-ESXi-Host-Updater

This was a simple script to automatically update and ESXi box

# Analysis
* Section 1 - Prints out the current installed version
```
echo "Current version: "
current="$(esxcli software profile get | sed '1!d' \
	| cut -d' ' -f2)"
echo "${current}"
```
* Section 2 - crawls the site for the most recent version
```

echo "Latest version of ESXi: "
latest="$(esxcli software sources profile list \
	--depot=https://hostupdate.vmware.com/software/VUM/PRODUCTION/main/vmw-depot-index.xml \
	| sort -k4 \
	| tail -2 | head -1 \
	| sed \
	-e 's/VMware.*$//' )"
echo "${latest}"
```
* Section 3 - Checks if the box is up to date and asks for confirmation on installation if it isn't
```
if [ ${current}=${latest} ]
then
	echo "Up to date"
else
	read -p "Update host from ${current} to ${latest}? (y/N): " confirm
	case "$confirm" in
		[yY] | [yY][eE][Ss]) update=true;;
		*) exit 1;;
	esac
fi
```
* Section 4 - Actually runs the update if there is one and the prompt was accepted
```
if [ "$update" = true ]
then
	echo "Updating to ${latest}..."
	esxcli software profile update -d https://hostupdate.vmware.com/software/VUM/PRODUCTION/main/vmw-depot-index.xml -p ${latest}
fi
```