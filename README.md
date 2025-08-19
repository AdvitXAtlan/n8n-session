## 🚀 How to Import Workflows into n8n

### Import from File (Recommended)

1. **Open n8n**: Navigate to your n8n instance in your web browser
2. **Create New Workflow**: Click on "Create workflow" or go to an existing workflow
3. **Access Import Menu**:
   - Look for the **three dots menu (⋯)** in the top-right corner of the interface
   - Click on the three dots to open the dropdown menu
4. **Select Import Option**: Click on **"Import from file"**
5. **Choose JSON File**:
   - A file picker dialog will open
   - Browse and select the desired `.json` file from this repository
   - Click "Open" or "Select"
6. **Import Complete**: The workflow will be automatically imported and displayed in your n8n canvas

## 🆘 Troubleshooting

### Common Issues:

**Missing Credentials**:

- Set up all required service credentials before activating workflows
- Verify API keys and OAuth tokens are valid

**Nodes Not Found**:

- Some workflows may require community nodes or specific n8n versions
- Install missing node packages if needed

**Webhook Issues**:

- Regenerate webhook URLs if they conflict with existing workflows
- Ensure webhook endpoints are accessible from external services
