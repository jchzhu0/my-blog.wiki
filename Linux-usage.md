## Chinese

Chinese font: 
<pre>sudo yum install fonts-chinese.noarch</pre>

Chinese keyboard inputer: 
<pre>
sudo yum install scim
sudo yum install scim-pinyin
</pre>

## Tmux to shell multiple host at same time
http://tmux.github.io/

1. start tmux
<pre>tmux</pre>

2. splite screen
<pre>
ctrl-b %    split the pane vertically
ctrl-b "    split the pane horizontally
ctrl-b ->   move to right pane
ctrl-b &lt;-   move to left pane
</pre>
3. open another terminal tab
<pre>
`tmux set synchronize-panes on` #enable operate all pane at same time
`tmux set synchronize-panes off` #disable operate all pane at same time
</pre>
