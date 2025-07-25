# Ranged Rubric Plugin: User Guide

## Table of Contents

- [Overview](#overview)
- [Activating the Ranged Rubric in an Activity](#activating-the-ranged-rubric-in-an-activity)
- [Defining the Ranged Rubric](#defining-the-ranged-rubric)
  - [Adding Criteria](#adding-criteria)
  - [Defining Levels for Each Criterion](#defining-levels-for-each-criterion)
- [Rubric Options](#rubric-options)
  - [Always Show Definition](#always-show-definition)
  - [Enable Remarks](#enable-remarks)
  - [Show Description to Students](#show-description-to-students)
  - [Show Score to Students](#show-score-to-students)
  - [Show Description During Evaluation](#show-description-during-evaluation)
  - [Show Score During Evaluation](#show-score-during-evaluation)
  - [Sort Order for Levels](#sort-order-for-levels)
  - [Lock Zero Points](#lock-zero-points)
- [Previewing and Saving the Rubric](#previewing-and-saving-the-rubric)
- [Using the Rubric for Grading](#using-the-rubric-for-grading)
- [Downloading the Rubric as PDF](#downloading-the-rubric-as-pdf)
- [Regrading After Rubric Changes](#regrading-after-rubric-changes)
- [Mapping Rubric Score to Gradebook](#mapping-rubric-score-to-gradebook)

## Overview

The **Ranged Rubric** plugin extends Moodle’s core Rubric grading method by adding support for point ranges per level. Instructors can define multiple criteria, each with a set of levels that cover a range of points, allowing more flexible grading scales.

## Activating the Ranged Rubric in an Activity

1. Go to the activity (e.g., Assignment) you want to grade with a ranged rubric.
2. Click **Edit settings**.
3. Expand the **Grade** section, then **Advanced grading**.
4. Select **Ranged rubric** from the grading method dropdown and click **Save and display**.
5. Click **Define rubric** to start configuring your criteria and levels.

## Defining the Ranged Rubric

### Adding Criteria

- Click **Add criterion** to insert a new criterion.
- Enter a description for the criterion. Each criterion must have a non-empty description.
- Use **Move up** / **Move down** to reorder criteria.
- Click **Delete criterion** to remove a criterion, or **Duplicate criterion** to copy it.

### Defining Levels for Each Criterion

Each criterion must have at least two levels, and each level must define a unique point value:

- Click **Add level** under a criterion to add a new level.
- Enter a level definition and assign a point range. The level definition cannot be empty.
- Point ranges must be valid numbers and unique per criterion.
- To remove a level, click **Delete level**.

## Rubric Options

Below the criteria table, configure how the rubric behaves:

### Always Show Definition

Allow users to preview the rubric design before grading. If disabled, students see the rubric only after grading.

### Enable Remarks

Allow graders to add text remarks for each criterion.

### Show Description to Students

Display criterion and level descriptions to students when they view the rubric.

### Show Score to Students

Display point values for each level to students when they view the rubric.

### Show Description During Evaluation

Display criterion and level descriptions to graders during evaluation.

### Show Score During Evaluation

Display point values for each level to graders during evaluation.

### Sort Order for Levels

- **Descending by number of points** (highest range first)  
- **Ascending by number of points** (lowest range first)

### Lock Zero Points

This setting only applies if the sum of the minimum number of points across all criteria is greater than 0.  
If enabled, the rubric’s minimum achievable score becomes the activity’s minimum grade.  
If disabled, the rubric’s minimum score maps to the activity’s minimum grade (0 unless using a scale).

## Previewing and Saving the Rubric

- Click **Preview rubric** to review your rubric design in a read-only view.
- Use **Save as draft** to save your changes without making the rubric available to students.
- Use **Save rubric and make it ready** to finalize the rubric and make it active.

## Using the Rubric for Grading

After defining and saving the rubric:

1. Navigate to the grading interface of the activity.
2. For each submission, select the appropriate level for each criterion.
3. The total score is calculated automatically based on selected ranges.
4. Optionally add overall feedback in the **Additional feedback** section.

## Downloading the Rubric as PDF

Click **Download PDF** to generate and download a printable version of the rubric.

## Regrading After Rubric Changes

If you modify a rubric that has existing grades:

- You will be prompted to mark for regrade.  
- Students cannot view the updated rubric until their attempts are regraded.

## Mapping Rubric Score to Gradebook

The plugin maps rubric scores to the activity’s grade scale automatically:

- The minimum rubric score maps to the activity’s minimum grade.  
- The maximum rubric score maps to the activity’s maximum grade.  
- Intermediate scores are scaled proportionally.  

If using a scale, scores are rounded and converted to the nearest scale element.

To alter this mapping, adjust the **Lock Zero Points** option when defining the rubric.
