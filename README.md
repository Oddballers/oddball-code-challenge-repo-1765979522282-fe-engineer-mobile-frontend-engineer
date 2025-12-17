# oddball-code-challenge-repo-1765979522282-fe-engineer-mobile-frontend-engineer

# Coding Challenge

## Problem Description
Welcome, Mobile! In this coding challenge for the Mobile Frontend Engineer position, you will be tasked with building a simple React Native application. This challenge is designed for junior level developers and will assess your ability to create functional components, manage state, and implement basic testing.

## Requirements
- Create a simple mobile app that displays a list of items.
- Users should be able to add new items to the list.
- Each item should have a delete button to remove it from the list.
- Implement basic unit tests using Jest.
- Ensure that the app is functional and user-friendly.

## Technical Specifications  
- Use React Native for the frontend implementation.
- Use Ruby on Rails as a mock backend (minimal setup).
- Implement testing with Jest and Detox for the UI.
- The app should be completed within 90 minutes.

## Starter Files

### File 1: App.js
```javascript
import React, { useState } from 'react';
import { View, TextInput, Button, FlatList, Text } from 'react-native';

const App = () => {
  const [item, setItem] = useState('');
  const [items, setItems] = useState([]);

  const addItem = () => {
    if (item.length > 0) {
      setItems([...items, item]);
      setItem('');
    }
  };

  const deleteItem = (index) => {
    const newItems = items.slice();
    newItems.splice(index, 1);
    setItems(newItems);
  };

  return (
    <View>
      <TextInput
        value={item}
        onChangeText={setItem}
        placeholder="Enter item"
      />
      <Button title="Add Item" onPress={addItem} />
      <FlatList
        data={items}
        renderItem={({ item, index }) => (
          <View>
            <Text>{item}</Text>
            <Button title="Delete" onPress={() => deleteItem(index)} />
          </View>
        )}
        keyExtractor={(item, index) => index.toString()}
      />
    </View>
  );
};

export default App;
```

### File 2: App.test.js  
```javascript
import React from 'react';
import { render, fireEvent } from '@testing-library/react-native';
import App from './App';

test('it should add an item to the list', () => {
  const { getByPlaceholderText, getByText } = render(<App />);
  
  fireEvent.changeText(getByPlaceholderText('Enter item'), 'Test Item');
  fireEvent.press(getByText('Add Item'));
  
  expect(getByText('Test Item')).toBeTruthy();
});

test('it should delete an item from the list', () => {
  const { getByPlaceholderText, getByText } = render(<App />);
  
  fireEvent.changeText(getByPlaceholderText('Enter item'), 'Test Item');
  fireEvent.press(getByText('Add Item'));
  
  fireEvent.press(getByText('Delete'));
  
  expect(getByText('Test Item')).toBeFalsy();
});
```

### File 3: App.mock.js (if applicable)
```javascript
const mockFetchItems = () => {
  return Promise.resolve([
    { id: 1, name: 'Item 1' },
    { id: 2, name: 'Item 2' },
  ]);
};

export default mockFetchItems;
```

## Sample Data (if applicable)
N/A

## Evaluation Criteria
- Correctness of the implemented features.
- Code quality and readability.
- Proper use of React state and props.
- Quality of unit tests and coverage.

## Submission Instructions
- Please submit your project as a zip file containing all source code files.
- Ensure that the project runs without errors.
- Include a README file with instructions on how to install and run the app.