===D3===

https://github.com/d3/d3/wiki/Tutorials

===Grease monkey===

http://hayageek.com/greasemonkey-tutorial/

===Bar chart===

<pre>
var options ={
      segmentStrokeWidth:1,
      animation: false,
      scaleShowLabels: true,
      showScale: true,
      scaleShowLabels: true
    };
    
    var data = {
      labels : &lt;%= raw @label %>,
      datasets : [
        
        {
          fillColor : "rgba(151,187,205,0.5)",
          strokeColor : "rgba(151,187,205,1)",
          data : &lt;%= @distribution %>
        }
      ]
    }   
        
    var ctx = $("#bar_chart").get(0).getContext("2d");
    var myChart = new Chart(ctx).Bar(data, options);

 // click on distribution btn
  $(document).on('click', '#distribution_btn', function() {
      $('body').addClass('loading');
      
      // clear prev distribution
      $("#bar_chart").replaceWith('<canvas id="bar_chart" width="800" height="400"></canvas>');
      $("#sample_list").html('');
    
    
      $('#distribution_form').submit();
    });
    
  // sample when click distribution bar
  $(document).on('click', '#bar_chart', function(evt){
      var activeBars = myChart.getBarsAtEvent(evt);
      if(activeBars[0] == undefined){return;}
           
      $('body').addClass('loading');       
      
      var range=activeBars[0].label.split("-");
      $("#sample_x").attr("value", range[0]);
      $("#sample_y").attr("value", range[1]);
      $("#sample_count").attr("value", $("#sample_count_tmp").val());
      $("#sample_form").submit();
    });
&lt;canvas id="bar_chart" width="800" height="400">&lt;/canvas>

&lt;!--sample form-->
&lt;div class="row">
  &lt;%= form_tag sample_list_path, :id => "sample_form", :remote => true, :method => 'post' do %>
  &lt;%= hidden_field_tag "sample_x"%>
  &lt;%= hidden_field_tag "sample_y"%>
  &lt;% end %>
&lt;/div>
</pre>