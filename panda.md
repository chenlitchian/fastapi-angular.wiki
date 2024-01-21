```
import csv
import random
names = [
    'Emma', 'Liam', 'Olivia', 'Noah', 'Ava', 'Isabella', 'Sophia', 'Mia', 'Charlotte', 'Amelia',
    'Harper', 'Evelyn', 'Abigail', 'Emily', 'Elizabeth', 'Mila', 'Ella', 'Avery', 'Scarlett', 'Grace',
    'Chloe', 'Victoria', 'Riley', 'Aria', 'Lily', 'Zoey', 'Hannah', 'Lillian', 'Layla', 'Penelope',
    'Natalie', 'Lucy', 'Stella', 'Aurora', 'Savannah', 'Brooklyn', 'Zoe', 'Audrey', 'Leah', 'Samantha',
    'Allison', 'Eleanor', 'Maya', 'Hazel', 'Violet', 'Ellie', 'Skylar', 'Paisley', 'Claire', 'Bella',
    'Aurora', 'Nora', 'Sarah', 'Caroline', 'Genesis', 'Kennedy', 'Elena', 'Naomi', 'Sadie', 'Adeline',
    'Hailey', 'Gabriella', 'Alice', 'Kinsley', 'Taylor', 'Rylee', 'Aurora', 'Zoe', 'Ellie', 'Brooklyn',
    'Savannah', 'Scarlett', 'Violet', 'Hazel', 'Aurora', 'Luna', 'Nora', 'Bella', 'Stella', 'Mila',
    'Paisley', 'Genesis', 'Penelope', 'Emilia', 'Eleanor', 'Everly', 'Aria', 'Avery', 'Leah', 'Aubrey',
    'Camila', 'Hannah', 'Lily', 'Addison', 'Ellie', 'Zoey', 'Lucy', 'Nora', 'Scarlett', 'Grace'
]

lowercase_names = [name.lower() for name in names]

with open('bigdata.csv', 'w', newline='') as csvfile:
    writer = csv.writer(csvfile)
    
    writer.writerow(['userid', 'safe_name'])


    for _ in range(10000000):

        # Set the probability of true
        probability_true = 0.0001

        # Generate a random boolean value
        random_value = True if random.random() < probability_true else False
        
        userid = random.choice(lowercase_names)
        same_safe = str(_)
        if random_value:
            same_safe = 'catch'
        
        safe_name = f'{userid}_{same_safe}_part' + random.choice(['A', 'B'])
        writer.writerow([userid, safe_name])
        
```


```
import pandas as pd
import time

start_time = time.time()

df = pd.read_csv('bigdata.csv')

df['safe_name_base'] = df['safe_name'].str.replace('partA|partB', '', regex=True)

# Check for the presence of 'partA' and 'partB' in 'safe_name'
df['has_partA'] = df['safe_name'].str.contains('partA')
df['has_partB'] = df['safe_name'].str.contains('partB')


filtered_df_A = df[df['has_partA']]
filtered_df_B = df[df['has_partB']]

# intersection_df = filtered_df_A.merge(filtered_df_B, on=['safe_name_base', 'userid'])
intersection_df = pd.merge(filtered_df_A, filtered_df_B, on=['safe_name_base', 'userid'])

result = intersection_df

print(f"you have {len(result)} result")
result.to_csv('result.csv')

result_end_time = time.time() - start_time
print(f"result_end_time time: {result_end_time} seconds for {len(df)} datasets")
```