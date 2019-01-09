git from starting onwards
----------------------------------

1.install git in ur system
2.set global user
  git config --global user.name "shiva krishna"

3.set email
   git config --global user.email "shivakrishna.d16@gmail.com"

4.git init

5.git remote add origin https://gitlab.com/shivakrishna12/my-app.git

6.git add .( before commit we need to run this command)

7. git commit -m "intial commit"

8.git push -u origin master

git push -u origin master --force(master to master)


git status

==========================================================

9. git branch(shows the all branches)

before creating new branch,compulsary we are in master branch(git checkout master)

10.git branch <new branch name>(create new branch from command line//)

11.git checkout <branch name>(switched to particular branch)

12.git checkout -b <new branch name>(this command creates new branch and switched to new branch)


13.after modified in some file
   
    git status(tell the status of the git)
    
    git add .(add all the changes)
    
    git add filename (add only particular file)

   git commit -m "commit message"


14.next changes push to newbranch first like


     git push origin <new branch name>

 
next checkout master 

   git checkout master
  
  git merge newbranchname

then if u want new branch ..create here.at that u will get updated code

  git status

  git push


=================================================================================

14. git pull
15.git diff


### Git-ubuntu History Commands:
    1  nodejs -v
    2  sudo apt update
    3  apt list --upgradable
    4  nodejs -v
    5  nodejs -version
    6  nodejs --version
    7  sudo apt install nodejs
    8  nodejs -v
    9  sudo apt install npm
   10  sudo apt update
   11  sudo apt install software-properties-common apt-transport-https wget
   12  wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -
   13  sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"
   14  sudo apt install code
   15  code
   16  sudo npm install -g create-react-app
   17  reactjs -v
   18  cd Projects
   19  cd reactjs/
   20  create-react-app school-web
   21  npm start
   22  cd school-web
   23  npm start
   24  code
   25  cd Projects/
   26  cd reactjs/
   27  ls
   28  cd school-web/
   29  npm start
   30  cd
   31  cd Projects
   32  cd reactjs/
   33  npm start
   34  cd school-web/
   35  npm start
   36  npm -v
   37  nodejs -v
   38  cd
   39  sudo apt install npm
   40  npm -v
   41  cd Projcts
   42  cd Projects/
   43  cd reactjs/
   44  cd school-web/
   45  npm start
   46  sudo apt-get purge npm
   47  sudo apt install npm
   48  sudo apt-get install -y nodejs
   49  sudo apt-get install -y npm
   50  sudo npm install -g npm
   51  np -v
   52  npm -v
   53  cd sudo npm install -g create-react-app
   54  sudo npm install -g create-react-app
   55  cd Projects/
   56  cd reactjs
   57  create-react-app hello-world
   58  cd hello-world
   59  npm start
   60  cd
   61  cd /hello-world
   62  cd Projects/
   63  cd reactjs/
   64  cd /hello-world
   65  cd
   66  sudo npm install -g create-react-app
   67  create-react-app hello-world
   68  cd hello-world
   69  npm start
   70  Error: watch /home/sk/hello-world/public ENOSPC
   71  cd
   72  git clone https://github.com/facebook/watchman.git
   73  sudo apt install git
   74  git clone https://github.com/facebook/watchman.git
   75  cd watchman/
   76  git checkout v4.9.0
   77  sudo apt-get install -y autoconf automake build-essential python-dev
   78  ./autogen.sh 
   79  sudo apt-get install libtool
   80  ./autogen.sh 
   81  ./configure 
   82  cd ls
   83  ls
   84  ./configure.ac
   85  make
   86  sudo make install
   87  ./autogen.sh
   88  curl https://pkgconfig.freedesktop.org/releases/pkg-config-0.29.tar.gz -o pkgconfig.tgz
   89  sudo apt install curl
   90  curl https://pkgconfig.freedesktop.org/releases/pkg-config-0.29.tar.gz -o pkgconfig.tgz
   91  ./autogen.sh
   92  cd
   93  curl https://pkgconfig.freedesktop.org/releases/pkg-config-0.29.tar.gz -o pkgconfig.tgz
   94  tar -zxf pkgconfig.tgz && cd pkg-config-0.29
   95  ./configure && make install
   96  cd watch
   97  cd
   98  cd watchman/
   99  curl https://pkgconfig.freedesktop.org/releases/pkg-config-0.29.tar.gz -o pkgconfig.tgz
  100  tar -zxf pkgconfig.tgz && cd pkg-config-0.29
  101  ./configure && make install
  102  cd
  103  cd watchman
  104  ./configure && make install
  105  cd
  106  cd hello-world/
  107  git clone https://github.com/facebook/watchman.git
  108  cd watchman/
  109  git checkout v4.9.0
  110  sudo apt-get install -y autoconf automake build-essential python-dev
  111  ./autogen.sh 
  112  cd
  113  cd hellow
  114  cd hello-world/
  115  run npm install
  116  npm install
  117  sudo npm install
  118  npm -v
  119  npm start
  120  cd
  121  npx create-react-app my-app
  122  cd my-app
  123  npm start
  124  cd my-app/
  125  npm start
  126  history
  127  node -v
  128  npm --v
  129  npm -v
  130  cd my-app/
  131  npm start
  132  cd my-app/
  133  npm start
  134  npm run build
  135  npm start
  136  cd my-app/
  137  npm start
  138  npm run build
  139  npm start
  140  code
  141  cd Projects/
  142  npx create-react-app my-app
  143  cd my-app/
  144  npm start
  145  npm run build
  146  sudo npm run build
  147  sudo npm start
  148  cd Projects
  149  cd my-app/
  150  npm start
  151  cd
  152  npm version
  153  sudo npm update check
  154  sudo chown -R
  155  npm build
  156  npm start
  157  sudo npm install
  158  npm start
  159  npm cache clean
  160  cd Projects
  161  cd my-app/
  162  npm start
  163  npm cache clean
  164  sudo npm install -g npm
  165  npm start
  166  npm init
  167  npm start
  168  react-scripts start
  169  cd my-app/
  170  npm start
  171  code
  172  cd Projects
  173  cd my-app/
  174  npm start
  175  cd porjects
  176  cd Projects/
  177  cd my-app/
  178  npm start
  179  npm install react-router-dom --save
  180  npm start
  181  cd Projects
  182  cd my-app/
  183  npm start
  184  git --version
  185  cd Projects
  186  cd my-app/
  187  git init
  188  git clone git@gitlab.com:shivakrishna12/my-app.git
  189  git add Home.jsx
  190  git add Components
  191  cd
  192  cd projects
  193  cd Projects/
  194  cd my-app/
  195  git init
  196  git config --global user.name "shiva krishna"
  197  git config --global user.email "shivakrishna.d16@gmail.com"
  198  git init
  199  git remote add origin https://gitlab.com/shivakrishna12/my-app.git
  200  git add
  201  git add .
  202  git commit -m "Initial commit"
  203  git push -u origin master
  204  git status
  205  git commit -m "small change in about file"
  206  git status
  207  git add
  208  git add .
  209  git commit -m "second commit"
  210  git push -u origin master
  211  cd Projects
  212  cd my-app/
  213  npm start
  214  cd Projects
  215  cd my-app
  216  npm start
  217  npm run build
  218  history
  219  code
  220  cd Projects/
  221  cd my-app/
  222  npm start
  223  cd Projects
  224  cd my-app/
  225  git status
  226  git add .
  227  git commit -m "Employee registration form"
  228  git push -u origin master
  229  cd Projects
  230  cd my-app
  231  git status
  232  git checkout
  233  git checkout -b shivak@21-12-18
  234  git branch
  235  git checkout src/Components/CreateEmployee.js
  236  git checkout -b shivak@21-12-18
  237  cat favcharacter
  238  git push -u origin shivak@21-12-2018
  239  git push -u origin master
  240  git pull
  241  git status
  242  git add src/Components/CreateEmployee.js
  243  git commit -m "new chnages test"
  244  git push -u origin shivak@21-12-2018
  245  git branch
  246  git status
  247  git branch git merge shivak@21-12-18
  248  git status
  249  git add .
  250  git commit
  251  cd projects
  252  cd my-app/
  253  git status
  254  cd
  255  cd Projects/
  256  cd my-app/
  257  git status
  258  git merge shivak@21-12-18
  259  git commit -m "test";
  260  git merge master
  261  git checkout master
  262  git pull
  263  git status
  264  git checkout -b shivak@21Dec18
  265  git status
  266  git commit -m"testing git";
  267  git add.
  268  git add .
  269  git commit -m 'test git';
  270  git merge
  271  git merge origin/master
  272  git status
  273  git merge master
  274  git push origin master
  275  git merge shivak@21Dec18
  276  git log --oneline
  277  git checkout shivak@21/12/18
  278  git branch
  279  git checkout master
  280  git branch
  281  git checkout shivak@21Dec18
  282  git merge master
  283  git status
  284  git checkout master
  285  git merge shivak@21Dec18
  286  git status
  287  git push
  288  cd Projects
  289  ls
  290  cd my-app/
  291  npm run start
  292  cd Projects
  293  cd my-app
  294  npm start
  295  cd Projects/
  296  cd my-app
  297  npm run build
  298  npm start
  299  cd Projects/
  300  cd my-app/
  301  npm install --save react redux
  302  cd Projects
  303  git clone https://github.com/gothinkster/react-redux-realworld-example-app.git
  304  cd Projects/
  305  cd my-app/
  306  npm start
  307  cd Projects
  308  cd my-app/
  309  npm install --save redux-starter-kit
  310  npm start
  311  cd Projects
  312  cd my-app/
  313  npm start
  314  cd Projects
  315  cd react-redux-
  316  cd react-redux
  317  npm start
  318  npm install
  319  npm start
  320  git clone git@github.com:the-road-to-learn-react/react-redux-example.git
  321  ls
  322  cd Projects
  323  git clone git@github.com:the-road-to-learn-react/react-redux-example.git
  324  sudo git clone git@github.com:the-road-to-learn-react/react-redux-example.git
  325  cd..
  326  gcc
  327  neeva.gcc
  328  clear
  329  ls
  330  cd Projects/
  331  cd react-redux
  332  npm start
  333  cd Projects/
  334  cd react-redux
  335  npm start
  336  npm install
  337  npm start
  338  cd
  339  cd Projects/
  340  cd my-app/
  341  npm start
  342  cd Projects/
  343  cd my-app/
  344  npm instal
  345  npm install
  346  npm start
  347  clear
  348  cd Projects
  349  cd my-app/
  350  npm start
  351  cd Desktop/
  352  ls
  353  cd ..
  354  mkdir git
  355  cd git/
  356  mkdir react
  357  cd react/
  358  git clone https://github.com/miguelsaddress/Contact-List-React-Redux.git
  359  cd Contact-List-React-Redux/
  360  ls
  361  npmm install
  362  npm install
  363  npm start
  364  cd projects
  365  cd Projects/
  366  cd my-app/
  367  git status
  368  git add .
  369  git commit -m "get the data";
  370  git status
  371  git push origin master;
  372  git status
  373  git add .
  374  git commit -m "delete record from table"
  375  git push origin master
  376  cd Projects/
  377  cd my-app/
  378  npm start
  379  cd Projects/
  380  cd my-app/
  381  npm start
  382  npm install
  383  npm start
  384  cd Projects
  385  cd my-app/
  386  npm start
  387  react-scripts start
  388  sudo react-scripts start
  389  sudo npm start
  390  clear
  391  npm start
  392  cd Projects/
  393  cd my-app/
  394  npm start
  395  cd Projects/
  396  cd my-app/
  397  npm start
  398  cd Projects/
  399  cd reduxProjects/
  400  ls
  401  cd redux-crud-example/
  402  cd Projects
  403  cd my-app
  404  npm start
  405  sudo npm start
  406  cd Project
  407  cd Projects/
  408  mkdir redux
  409  cd mkdir redux/
  410  sudo mkdir redux
  411  mkdir cd
  412  cd
  413  sudo mkdir Projects/NewFolder
  414  cd Projects/
  415  cd NewFolder/
  416  sudo mkdir Projects/redux
  417  cd
  418  sudo mkdir Projects/redux
  419  sudo mkdir Projects/reduxProjects
  420  cd Projects/
  421  cd reduxProjects/
  422  sudo git clone https://github.com/brandiqa/redux-crud-example.git
  423  npm start
  424  ls
  425  cd redux-crud-example/
  426  npm start
  427  npm install
  428  sudo npm install
  429  npm start
  430  cd backend/
  431  npm install
  432  cd Projects/
  433  mkdir CrashCourse
  434  cd CrashCourse/
  435  git clone https://github.com/bradtraversy/redux_crash_course.git
  436  cd ls
  437  ls
  438  cd redux_crash_course/
  439  npm install
  440  npm start
  441  cd proje
  442  cd Projects/
  443  cd CrashCourse/
  444  history
  445  npx create-react-app my-redux-app
  446  cd
  447  cd Projects/
  448  cd my-app/
  449  npm start
  450  npm install
  451  npm start
  452  npm install
  453  cd Projects/
  454  cd my-app/
  455  npm start
  456  npm install
  457  npm audit fix
  458  npm start
  459  cd Projects
  460  cd my-app/
  461  npm start
  462  code
  463  cd Projects/
  464  cd my-app/
  465  npm i redux react-redux redux-thunk
  466  npm start
  467  npm install
  468  npm start
  469  npm install
  470  npm start
  471  sudo npm install
  472  npm start
  473  cd Projects/
  474  cd my-app/
  475  npm install
  476  npm start
  477  sudo mpm install
  478  sudo npm install
  479  npm start
  480  history
  481  npm audit fix
  482  npm start
  483  cd projects
  484  cd Projects/
  485  cd my-app/
  486  npm start
  487  cd Projects/
  488  cd my-app/
  489  npm start
  490  npm install
  491  npm start
  492  cd Projects/
  493  cd my-app/
  494  npm start
  495  npm aduting fix
  496  npm start
  497  history
  498  npm audit fix
  499  npm start
  500  npm audit fix
  501  cd Projects/
  502  cd my-app/
  503  npm start
  504  npm install
  505  npm start
  506  npm i npm
  507  npm start
  508  cd Projects/
  509  cd CrashCourse/
  510  ls
  511  cd my-redux-app/
  512  npm start
  513  cd
  514  cd Projects/
  515  ls
  516  cd CrashCourse/
  517  ls
  518  cd redux_crash_course/
  519  npm start
  520  cd Projects/
  521  cd CrashCourse/
  522  cd redux_crash_course/
  523  npm start
  524  cd Projects/
  525  cd my-app/
  526  npm start
  527  cd
  528  shutdown
  529  mkdir Python
  530  cd Python/
  531  git clone https://gitlab.com/Creston-India/crestron.git
  532  cd
  533  cd Projects/
  534  git clone https://github.com/fireyy/react-antd-admin.git
  535  cd react-antd-admin/
  536  npm start
  537  npm install
  538  npm start
  539  npm run dev
  540  npm run build
  541  npm start
  542  cd Projects/
  543  cd react-antd-admin/
  544  npm start
  545  npm run test
  546  npm run dev
  547  cd Projects/
  548  cd react-antd-admin/
  549  npm run dev
  550  cd Projects/
  551  cd my-app/
  552  git status
  553  git add .
  554  git commit -m "redux"
  555  git push origin master
  556  code
  557  cd Projects/
  558  cd react-antd-admin/
  559  npm run dev
  560  code .
  561  cd Projects/
  562  mkdir webpack
  563  cd webpack/
  564  mkdir react-app
  565  cd react-app/
  566  npm init
  567  npm i react react-dom --save
  568  npm i webpack webpack-dev-server webpack-cli --save
  569  npm install babel-core babel-loader babel-preset-env 
  570  npm install babel-core --save-dev
  571  npm install babel-loader --save-dev
  572  npm install babel-preset-env --save-dev
  573  npm install babel-preset-react --save-dev
  574  npm install html-webpack-plugin --save-dev
  575  type nul > index.html
  576  type nul > App.js
  577  type nul > main.js
  578  type nul > webpack.config.js
  579  type nul > .babelrc
  580  npm start
  581  npm install
  582  npm start
  583  npx babel-upgrade --write
  584  npm start
  585  cd Projects/
  586  cd webpack/
  587  ls
  588  cd react-app/
  589  npm start
  590  cd Projects/
  591  cd webpack/
  592  cd react-app/
  593  npm start
  594  npm i @babel/core
  595  npm start
  596  npm install
  597  npm start
  598  npm audit fix
  599  npm start
  600  cd Projects/
  601  cd webpack/
  602  cd react-app/
  603  npm start
  604  npm install --save-dev @babel/preset-es2015
  605  npm start
  606  c Projects/
  607  cd Projects/
  608  cd webpack/
  609  cd react-app/
  610  npm start
  611  cd webpack
  612  git clone https://github.com/mschwarzmueller/reactjs-basics.git
  613  ls
  614  cd reactjs-basics/
  615  npm run build
  616  npm install
  617  npm audit fix
  618  npm start
  619  npm run buid
  620  npm run build
  621  cd webpack/
  622  cd reactjs-app/
  623  npm init
  624  npm i react react-dom --save
  625  npm i webpack webpack-dev-server babel-loader babel-preset-es2016 bael-preset-react babel-preset-stage-2 --save-dev
  626  npm i webpack webpack-dev-server --save
  627  npm i babel-env --save
  628  npm i babel-loader
  629  npm i babel-preset-env --save
  630  npm i @babel/core@^7.0.0 --save 
  631  npm i  babel-preset-react babel-preset-stage-2 --save-dev
  632  npm start
  633  npm run build
  634  npm start
  635  npm run build
  636  npm -v
  637  cd webpack
  638  git clone git clone https://github.com/ReactJSResources/react-webpack-babel.git
  639  git clone https://github.com/ReactJSResources/react-webpack-babel.git
  640  ls
  641  cd react
  642  cd react-webpack-babel/
  643  npm install
  644  npm audit
  645  npm i --save-dev webpack-dev-server@3.1.14
  646  git clone https://github.com/Ruegen/webpack-example.git
  647  ls
  648  cd webpack-example/
  649  npm install
  650  npm start
  651  npm run build
  652  npm dev
  653  npm run dev
  654  ls
  655  cd webpack-example/
  656  npm install
  657  npm run watch
  658  sudo npm start
  659  git clone https://github.com/joeldenning/simple-single-spa-webpack-example.git
  660  cd simple-single-spa-webpack-example/
  661  npm install
  662  npm audit fix
  663  npm run watch
  664  cd webpack
  665  cd reactjs-f
  666  cd react-final/
  667  npm init
  668  npm i react react-dom --save
  669  npm install webpack webpack-dev-server babel-loader babel-preset-es2015 babel-preset-react babel-preset-stage2 --save-dev
  670  npm install webpack webpack-dev-server babel-loader babel-preset-es2015 babel-preset-react  --save-dev
  671  npm install --save-dev babel-preset-stage-2
  672  npm start
  673  cd webpack
  674  cd react-final/
  675  npm init -y
  676  npm i react react-dom --save
  677  mkdir app
  678  cd app
  679  touch index.css index.js
  680  npm install --save-dev @babel/core @babel/preset-env @babel/preset-react webpack webpack-cli webpack-dev-server babel-loader css-loader style-loader html-webpack-plugin
  681  cd
  682  cd webpack
  683  cd react-final/
  684  npm run create
  685  cd webpack
  686  cd react-final/
  687  npm run create
  688  npm run start
  689  history
  690  git init
  691  git status
  692  git clone https://github.com/shivakrishna12/react-final.git
  693  git status
  694  git add .
  695  git rm --cached react-final
  696  git add
  697  git add .
  698  git commit -m "react webpack";
  699  git origin push master
  700  git --help
  701  git push origin master
  702  git push -u  origin master
  703  git push -u master
  704  git push --set-upstream master master
  705  git remote add origin https://github.com/shivakrishna12/react-final.git
  706  git add .
  707  git commit -m "react-webpack"
  708  git push origin master
  709  git checkout
  710  git push origin master
  711  git pull master
  712  git checkout origin
  713  git checkout master
  714  git branch
  715  git push
  716  git push origin master
  717  git checkout master
  718  git push -u origin master
  719  git push --help
  720  git push all
  721  git push --help
  722  git push --all;
  723  git status
  724  git init
  725  git remote add origin https://github.com/shivakrishna12/react-final.git
  726  git status
  727  git add .
  728  git commit -m "hhdhd";
  729  git push origin master
  730  git fetch origin master
  731  git push origin master
  732  git status
  733  git push
  734  git push --set-upstream origin master
  735  git pull
  736  gti pull master
  737  git pull master
  738  git status
  739  clear
  740  git status
  741  git branch masterone
  742  git checkout masterone
  743  git merge masterone
  744  git status
  745  clear
  746  git status
  747  rm -rf .git
  748  git status
  749  git init
  750  git remote add origin https://github.com/shivakrishna12/react-final.git
  751  git status
  752  git add .
  753  git commit -m "reactjs webpack";
  754  git push origin master
  755  git push origin Master1
  756  git push origin master --force
  757  git branch
  758  git checkout master
  759  git branch shivak@01-2019
  760  git checkout shivak@01-2019
  761  git status
  762  git branch
  763  git add .
  764  git commit -m "testing";
  765  git push origin master
  766  git push origin shivak@01-2019;
  767  git branch
  768  git checkout master
  769  git branch shivak@08-01-2019
  770  git checkout shivak@08-01-2019
  771  git pull
  772  git pull shivak@08-01-2019
  773  git pull master
  774  git status
  775  git checkout master
  776  git pull master
  777  git branch
  778  git checkout shivak@01-2019
  779  git checkout shivak@08-01-2019
  780  git checkout shivak@01-2019
  781  git checkout master
  782  git merge shivak@01-2019
  783  git branch
  784  git checkout shivak@08-01-2019
  785  git branch master
  786  git branch
  787  git checkout master
  788  git merge  shivak@08-01-2019
  789  git checkout  shivak@08-01-2019
  790  git status
  791  git add .
  792  git commit
  793  git push shivak@08-01-2019
  794  git push origin shivak@08-01-2019
  795  git checkout master
  796  git merge shivak@08-01-2019
  797  git checkout master
  798  git status
  799  git reset app/index.html
  800  git status
  801  git merge shivak@01-2019
  802  git status
  803  git compare
  804  git --help
  805  git diff
  806  git checkout master
  807  git branch shivak@jan-08
  808  git checkout shivak@jan-08
  809  git status
  810  git add .
  811  git commit -m "lucky person"
  812  git push origin shivak@jan-08
  813  git checkout master
  814  git merge shivak@jan-08--->before merge new branch ,at that we need to in master master,so before i checkoutted master branch..see above command
  815  git branch--->show all branhes
  816  git branch newShivaBranch---->create new branch
  817  git checkout newShivaBranch
  818  git status
  819  git add .
  820  git commit -m "djhs";
  821  git push origin newShivaBranch
  822  git master
  823  git checkout master
  824  git merge newShivaBranch 
  825  history

