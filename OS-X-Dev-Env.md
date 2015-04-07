Zsh, Iterm2, Sublime Text

## Links
* http://mikebuss.com/2014/02/02/a-beautiful-productive-terminal-experience/
* https://gist.github.com/kevin-smets/8568070
* http://lifehacker.com/5826055/make-your-keyboard-keys-repeat-properly-when-held-down-in-mac-os-x-lion
* http://spectacleapp.com/
* http://apple.stackexchange.com/questions/9659/what-window-management-options-exist-for-os-x

## zsh
* hotkey to toggle bring to front/hide: `OPT-SP`
* cycle thru tabs: `CMD+SHFT+]`, `CMD+SHFT+[`


### plugins
* git
* sublime
  * `stt` - open current directory in Sublime
* history
  * `hs <stuff-to-find>`
* vagrant
* npm

## Sublime Text
### Projects
Use Projects and switch between them to avoid having many windows open at one time. This requires you explicitly save a project file, which can either go in the same directory as the project itself, or somewhere else completely. I'm creating a single directly of all sublime project files, since I don't care to have them under source control. This means that in addition to cloning the repos, you must also create a new Sublime project file and save it off as part of the workflow. Note that you **cannot** have windows open to the other projects at the same time, else they won't show up in the Quick Switch Project list. http://www.joshuawinn.com/understanding-projects-in-sublime-text-saving-switching-etc/

* http://sublime-text-unofficial-documentation.readthedocs.org/en/latest/file_management/file_management.html
* enable vintage (vim): https://www.sublimetext.com/docs/3/vintage.html
* theme: https://github.com/jamiewilson/predawn
* use arrow keys to nav sidebar: `CTRL+0`, `ESC` to leave
* cycle through windows (BUT TRY TO AVOID THIS): `CMD+`` 
* GoTo anything: CMD+P
  * #term (find term in matching file)
  * :line_num (got to line number in matching file)
* toggle sidebar: CTRL+K,CTRL+B
* Command Palette: CMD+SHIFT+P
* close tab: CMD+W
* goto line number: CTRL+G
* goto matching bracket: CTRL+M
* change tab focus: CTRL+TAB
* switch window pane focus: CMD+K,CMD+left/right
* cycle through all tabs (across panes): CMD+SHIFT+]
* switch project: CMD+CTRL+P

## GitX
A much nicer looking alternative to `gitk` for OS X. Be sure to enable terminal access so you can `gitx` from any repo in the terminal. http://gitx.frim.nl/index.html. I use this almost exclusively for viewing graphical branch history, otherwise it's the CLI

## Vagrant
* Install Vagrant and VirtualBox on OS X

Vagrant's `rsync` capability is highly useful:

1. Add something like this to the `Vangrantfile`: `  config.vm.synced_folder "~/ozp/", "/home/vagrant/ozp", type: "rsync"` (default rsync options are good): http://docs.vagrantup.com/v2/synced-folders/rsync.html
2. Run `vagrant rsync` to rsync changes
3. Move files on Vagrant box to wherever they need to be 

## Postman REST Client
Postman is now packaged as a Chrome App (packaged app) and it's awesome

## Window Layout w/ BetterSnapTool ($1.99)
* Configure BetterSnapTool to use custom snap areas, approx top 75%, bottom 25%, full width on each
* Use Sublime Text in the top, zsh terminal in the bottom (w/ multiple tabs)
* CMD+TAB to switch between the two

BetterSnapTool also has handy shortcuts to make the selected window take up halves, thirds, or quarters of the screen

## Git
See Git Commands wiki page

