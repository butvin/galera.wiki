#___GIT__



##____HOW_TO_GIT____.md


***

		git config user.name
		git config user.email
		git config --global user.name "butvin"
		git config --global user.email ""
		git config core.fileMode false			
		 - игнорировать файлы, в которых поменялись права (chmod)
-----------------------------------------------------------------------------------------------------------------------
		git remote add origin <git@github.com:butvin/butvin.git>
		git push -u origin master
-----------------------------------------------------------------------------------------------------------------------
		git branch -M stable					merged with master branch (key -M)
		git push -u origin stable
		git checkout -b dev-start
		git push -u origin dev-start

-----------------------------------------------------------------------------------------------------------------------

		git branch -a 							посмотреть уделенные и локальные ветки
		git push origin --delete dev 			удалить на ремоте ветку dev
		git branch -d dev 						удалить локальную ветку dev


		#AUTO SAVE CREDENTIALS
		git config credential.helper store


		git clone ssh://git@github.com:butvin/the-sun-api.git htdocs
		git remote add origin ssh://git@github.com:butvin/the-sun-api.git

		git checkout -t origin/dev


		git branch --set-upstream-to origin/develop-remote


		git push --set-upstream origin master

		-------------------------------------------------------------------------------------
		git count-objects -v
					count: 17330
					size: 105236
					in-pack: 1173902
					packs: 16
					size-pack: 835390
					prune-packable: 0
					garbage: 0
					size-garbage: 0

		git gc  упаковует все в один пак	(сборщик мусора Garbage Collector)			

		find . -size +1G | cat >> .gitignore

		find . -size +49M
					./.git/objects/pack/pack-4dcf9d174912513c325c1046e00e88af228d17c4.pack


		du -h ./.git/objects/pack/pack-4dcf9d174912513c325c1046e00e88af228d17c4.pack

		git verify-pack -v ./.git/objects/pack/pack-4dcf9d174912513c325c1046e00e88af228d17c4.pack \
		  | sort -k 3 -n \
		  | tail -3

					6baf1c5046c5d8c735b3d7fcc97faec7435c51ae blob   78791343 8423508 186320597
					c7134e10131995a7e2ab5e02b8bb9a87a718e7df blob   180793487 18526947 153175233
					634a22d0cdde3596f0afeb3afded82831b09cb4c blob   590909619 13518465 172404619
					0123456

		git rev-list --objects --all | grep 634a22d			
					634a22d0cdde3596f0afeb3afded82831b09cb4c mfo/mct.bson
		 

		git log --oneline --branches -- mfo/mct.bson

		git rev-list --objects --all

		git rev-list --objects --all | grep pack-4dcf \
		  | sort -k 3 -n \
		  | tail -3

		git count-objects -v


		git filter-branch --index-filter 'git rm --cached --ignore-unmatch public/video/*.flv' --prune-empty -- --all
		rm -rf .git/refs/original/
		git reflog expire --expire=now --all
		git gc --prune=now
		git gc --aggressive --prune=now
		git repack -A -d
		$ du -h .git/objects/pack/*



		git rev-list --objects --all | grep 82c99a3
				82c99a3e86bb1267b236a4b6eff7868d97489af1 git.tgz



		# remove a tree from entire repo history
		git filter-branch --index-filter "git rm -rf --cached --ignore-unmatch $files" HEAD
		 
		# pull in a repo without the junk
		a git pull file://$(pwd)/myGitRepo

-----------------------------------------------------------------------------------------------------------------------
				#!/bin/bash
				#set -x 
				 
				echo 'https://stubbisms.wordpress.com/2009/07/10/git-script-to-show-largest-pack-objects-and-trim-your-waist-line/'
				IFS=$'\n';
				 

				objects=`git verify-pack -v .git/objects/pack/pack-*.idx | grep -v chain | sort -k3nr | head`
	
				echo "All sizes are in kB's. The pack column is the size of the object, compressed, inside the pack file."
				 
				output="size,pack,SHA,location"
				for y in $objects
				do
				    size=$((`echo $y | cut -f 5 -d ' '`/1024))
					# in bytes
				    compressedSize=$((`echo $y | cut -f 6 -d ' '`/1024))
				    # extract the SHA
				    sha=`echo $y | cut -f 1 -d ' '`
				    # find the objects location in the repository tree
				    other=`git rev-list --all --objects | grep $sha`
				    #lineBreak=`echo -e "\n"`
				    output="${output}\n${size},${compressedSize},${other}"
				done
				 
				echo -e $output | column -t -s ', '

-----------------------------------------------------------------------------------------------------------------------

		git rev-list --objects 
***
https://stubbisms.wordpress.com/2009/07/10/git-script-to-show-largest-pack-objects-and-trim-your-waist-line/
***
https://git-scm.com/book/ru/v2/Git-%D0%B8%D0%B7%D0%BD%D1%83%D1%82%D1%80%D0%B8-%D0%9E%D0%B1%D1%81%D0%BB%D1%83%D0%B6%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D1%8F-%D0%B8-%D0%B2%D0%BE%D1%81%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85
***
-----------------------------------------------------------------------------------------------------------------------
		git repack --max-pack-size=52428800 -a -d


		# 50 M
		52428800


		# 100M
		1024*1024*100 = 104857600

		 git verify-pack -v
-----------------------------------------------------------------------------------------------------------------------
		chown -R www-data:www-data /app && \
		chmod -R 755 /app