		<h3>Technical Details</h3>
		<p class="summary">
			The population explorer is rendered on a web page using d3.js. A call to the initialization function takes the form: <code>popExplore.init(element, data_path, settings)</code>, where <code>element</code> is a CSS selector for the HTML element in which to insert the tool, <code>data_path</code> is the file path for the dataset to use to generate the tool, and <code>settings</code> is a JavaScript object specifiying parameters for what components to include in the tool. This <code>settings</code> object can determine what controls to produce and in what section, whether the optional table or graphic is shown, etc.
		</p>	

		<p class="summary ex-code-expl">
			The code block below shows the call to the function that generated the <a href="../example1" >Basic Explorer</a> example:
		</p>
<pre class="code"><span class="code-type label">JavaScript</span><code>popExplore.init(
	//element
	".example-viz",
	//data
	"../data/cross.csv",
	//settings
	{
		denominator:[{name:"study",head:"Study",type:"cat"},
					 {name:"site",head:"Site",type:"cat"},
					 {name:"gender",head:"Gender",type:"cat"},
					 {name:"age",head:"Age",type:"num"}
					],
		numerator:[{name:"atopy8",head:"Positive Skin Tests",type:"num"},
			{names: ["mouse_pos","dog_pos","derfderp_pos","cat_pos","germanroach_pos","rat_pos","alter_pos" ,"ragweed_pos"],
				labels:["Mouse"    ,"Dog"    ,"Dust Mite"   ,"Cat"    ,"German Roach"   ,"Rat"    ,"Alternaria","Ragweed"], 
				head:"Individual Skin Tests",
				type:"checklist", positive:["1"]
				}
				  ],
		viz: true
	}
);</code></pre>
		<p class="summary ex-code-expl">
			This code shows that four controls are added to the denominator, (the Subpopulation section). Each control is defined with a <code>name</code> that matches the column in the dataset represented the variable, a <code>head</code> that specified the label displayed for the control, and a <code>type</code> that determines whether the variable is categorical or continuous. This same pattern is followed in the numerator section, which determines the controls that are shown in the Participant Characteristics section. The second control in this instance is a checklist, which groups several variables together into a grouped list. Finally, <code>viz</code> is set to <code>true</code>, which then requires a <code>height</code>, <code>width</code> and <code>margin</code> for the visualization graphic.
		</p>
		<p class="summary ex-code-expl">
			The parameters that can be specified in the <code>settings</code> object are outlined below:
		</p>
		<table class="table param-list">
			<thead>
				<tr>
					<th>Option</th>
					<th>Description</th>
					<th>Default Value</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td><code>denominator</code></td>
					<td>A superset of all the options that specify the controls for the Subpopulation section. These set the baseline group.
						This array can contain as many objects as there are variables in the dataset. Each object in the array must have at least 3 properties: <code>name</code>, <code>head</code>, and <code>type</code>.
						<br>
						<ul>
							<li><code>name</code>: the column from the dataset to be used to create the control</li>
							<li><code>head</code>: the label to be used for the control</li>
							<li><code>type</code>: determines the type of control to be rendered. options are:
								<ul>
									<li><code>"cat"</code> for categorical variables - creates a checkbox for each distinct value of that variable in the dataset</li>
									<li><code>"num"</code> for continuous variables - creates a slider with values spanning the range of that variable in the dataset</li>
									<li><code>"checklist"</code> for grouping a number of distinct variables together into a set of checkboxes. If this type is used, 3 more options must be set for this control:</li>
								</ul>
							</li>
							<li><code>names</code>: an array of strings matching the names of variables from the dataset that should be grouped in the checklist</li>
							<li><code>labels</code>: an array of strings to be used as labels for the checkboxes; the order of labels must match the order of their corresponding variables in <code>names</code></li>
							<li><code>positive</code>: an array that determines how the checklist variables are recognized as positive; the array can contain a single value that all positive values must match exactly or two values (minimum and maximum) to determine a numerical range within which all positive values must fall</li>
						</ul>
					</td>
					<td><label class="label label-required">N/A - Required</label></td>
				</tr>
				<tr>
					<td><code>numerator</code></td>
					<td>an array that is a superset of all the objects that specify the controls for the Participant Characterstics section. These filter the subpopulation. This array can contain as many objects as there are variables in the dataset. Each object follows the same pattern described above for <code>denominator</code>
					</td>
					<td><label class="label label-required">N/A - Required</label></td>
				</tr>
				<tr>
					<td><code>viz</code></td>
					<td>a true/false value to determine whether the grid displaying the current selection should display in the Summary section.</td>
					<td><code>false</code></td>
				</tr>
				<tr>
					<td><code>participantTable</code></td>
					<td>an object containing settings for how to display the optional Selected Participants table</td>
					<td>none (the table will not be displayed)</td>
				</tr>
				<tr>
					<td><code>participantTable.cols</code></td>
					<td>an array of strings matching the names of columns from the dataset that should be included in the Selected Participants table</td>
					<td>none</td>
				</tr>
				<tr>
					<td><code>participantTable.n</code></td>
					<td>a number that determines how many records should be displayed in the Selected Participants table at a time</td>
					<td>none</td>
				</tr>
				<tr>
					<td><code>participantTable.paginate</code></td>
					<td>a true/false value that determines whether the Selected Particpants table should allow pagination</td>
					<td>none</td>
				</tr>
				
			</tbody>
		</table>